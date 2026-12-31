# xxsshg 开发与发布经验

## egui 终端：批量绘制 run 的自然步进 ≠ 网格 cell_w → 缩放后光标"漂移"

### 问题
Ctrl+/- 缩放后在部分字号下，光标块与已输入文字之间出现最大 ~2 格空隙；小字号又正常。

### 根因
egui 光栅化后每字符步进（galley advance）与 q() 对齐过的 cell_w **不是每个字号都相等**：
实测（Consolas, ppp 1.2-1.6）20px 差 0.006px/字符（无感），25px 差 **−0.194**，35px 差
**+0.158**。0.8.4 把同样式 run 批量成一次 painter.text 后，整行按 egui 自然步进画，
差异沿行累积（36 字符 ≈7px≈2 格）；光标块按网格列画——于是「文字在漂，光标不动」。
定位关键：`render metrics` 诊断行（度量变化自动打点 galley20/20 vs cell_w）——一行日志
直接给答案，比 GUI 自动化复现快十倍。

### 修复
批量前判 `|adv_delta|×run长度 > 0.5px`：超阈值切**逐字符绘制**，x 一律取网格
`origin.x + col×cell_w`；单字符 galley 按 (字符,字号,颜色) 缓存（布局是开销大头，
mesh add 便宜），度量变化时清空。正常字号仍走批量快速路径。
配套教训：d241c05 把注释留成了 "Render PER CELL" 而代码已改批量——**注释与代码脱节
掩盖了回归**；改渲染策略时同帧改注释。

### 关键点
- 网格 UI 里任何「整段交给排版引擎画」的优化都必须先验证排版步进==网格步进，或做兜底
- `AdvVector` 类问题的诊断抓手：把「期望 vs 实际」的数字持续打进日志（本例的
  `render metrics` 行就是为此而生，一年后精确破案）

## "silence warnings" 掩盖真 bug：闭包内同名遮蔽让 Quick Connect 死了四个月

### 问题
快速连接对话框点 Connect / 回车均无反应，四个月无人发现（2026-08-31 引入 → 2026-12-31 才修）。

### 根因
加回车提交时在对话框闭包内写了 `let mut connect = connect || submit_on_enter;`——**遮蔽**
外层同名 flag：闭包内 `connect = true` 全部落在内部副本，`win.show()` 返回后外层永远 false。
编译器的 unused_mut 警告（外层 mut 从未被赋值）本可当场暴露遮蔽，但下一个 commit
"chore: silence warnings" 选择把 `mut` 删掉——症状消了，病根留着。

### 修复
去遮蔽：闭包直接 mutable capture 外层 flag（`if submit_on_enter { connect = true; }`），
配注释防复发（"must assign THESE locals; shadowing silently drops the result"）。

### 关键点
- **消警告 ≠ 修 bug**：unused_mut / unused variable 警告常常是逻辑错误的症状，先看
  警告为什么存在，再决定是改代码还是删变量
- 闭包内 `let mut x = x ...` 是静默遮蔽的经典形态；egui `Window::show` 等回调式 API
  尤其要检查回调内外同名变量是否同一个绑定
- 用户实际在用的交互路径（对话框提交）应有无头测试或至少手动回归清单，不能四个月盲区

## GUI 子系统 release：panic 被完全吞掉 → 必须挂 panic hook + 原生错误框

### 问题
Win10 虚拟机（VMware，无 3D 加速）双击 xxsshg.exe 秒退，无任何提示，无法定位。

### 根因
两个问题叠加：
1. 动态 CRT 链接（默认）：干净系统没有 VCRUNTIME140.dll（属于 VC++ Redistributable，
   Win10 只内置 UCRT 即 api-ms-win-crt-*），加载阶段就起不来；
2. `windows_subsystem="windows"` 的 release 构建没有控制台：eframe/glow 创建 OpenGL
   上下文失败（未装 guest tools 的 VM 只有 GDI Generic GL 1.1，glow 需 2.0+）内部
   `expect`/panic 或 `run_native` 返回 Err，全部不可见——就是「双击秒退」。

### 修复
- `.cargo/config.toml`：`[target.x86_64-pc-windows-msvc] rustflags = ["-C",
  "target-feature=+crt-static"]`，静态链接 MSVC CRT + UCRT → 真正单文件可移植
  （依赖里只剩 api-ms-win-core-synch-l1-2-0，Win8+ 系统自带）
- main.rs：`set_hook` 把 panic 写入 session-debug.log 并弹 `MessageBoxW`
  （`extern "system"` 直接声明 user32，不加依赖；`AtomicBool` 保证每进程只弹一次，
  防 tokio worker panic 刷屏）；`run_native` 的 Err 同样弹框，附 OpenGL/虚拟机
  3D 加速提示

### 关键点
- `windows_subsystem=windows` 的崩溃对用户 100% 不可见；GUI 程序发版前必须测
  「无 GPU/干净系统」路径
- 排查顺序：`--version` 能打印 = 加载器/CRT 无问题 → 剩图形初始化；设备管理器看
  显示适配器是「VMware SVGA 3D」还是「Microsoft 基本显示适配器」

## russh 端口转发：OpenSSH 的 tcpip-forward 成功应答在指定端口时不带端口号

### 问题
`-R 127.0.0.1:11999:...` 注册成功（打印却成了 `remote 127.0.0.1:0`），远端 `/dev/tcp` 能连上
11999 但立即 EOF；客户端侧 forwarded-tcpip 回来时查 `RemoteTable` 落空被拒。

### 根因
RFC 4254 的 tcpip-forward 确认应答只在**客户端请求端口 0**（服务器分配）时才携带 uint32 端口；
OpenSSH 对"指定了具体端口"的请求回的是**空载荷的成功应答**。russh `Handle::tcpip_forward`
把空应答解析成 0 并返回。我们据此把「远端端口 → 本地目标」映射注册到了 0 号端口，
而服务器实际绑定的还是请求的 11999，回连 `connected_port=11999` 自然查不到。

### 修复
`let bound = if replied == 0 { requested } else { replied };` —— 应答为 0 即视为
"端口原样绑定"，两处（注册表 key、对外展示行）都用 bound。CLI/GUI 两份 tunnel.rs 同步修。

### 关键点
- 第三方库对协议边界情况的"合理化"返回值（这里是 0）必须对照服务器实现（OpenSSH
  仅 0 请求时回显端口）确认语义，不能直接当真值用。
- 这类 bug 的表层现象（连上但空数据）与根因（查表 key 不匹配）隔了一层：先用
  `/dev/tcp`+`od` 确认"连接成功、零字节 EOF"，再倒推到 accept→open-channel→查表
  链路，比盯客户端日志快得多。

## eframe/tokio：Runtime 绝不能移进 App 创建闭包

### 问题
GUI 里所有 SSH 后台任务"写入成功但永远没有结果"，连接永远转圈，且无任何报错。

### 根因
eframe 的 AppCreator 闭包（`Box::new(move |cc| ...)`）在创建完 App 后即被丢弃。为图方便把
tokio `Runtime` 本体 move 进了该闭包 → Runtime 随闭包一起 drop → **所有后台任务被静默终止**
（tokio 任务被 drop 不产生任何日志），oneshot sender 随之关闭。

### 修复
Runtime 留在 main 作用域保活（其生命周期覆盖 run_native），只把 `rt.handle().clone()` 传给 App。

### 关键点
- tokio 任务静默死亡时，`oneshot::Receiver::try_recv()` 返回 `Closed`（而不是 Empty）——
  据此在 UI 层报"后台任务崩溃"才能让这类问题显形。
- 通用规则：**长生命周期资源（Runtime/连接池）绝不能进入短生命周期闭包**。

---

## egui 终端渲染：宽字符前的 ASCII 运行段被丢弃

### 问题
中英混排行里，中文前面的英文（含 shell prompt）整段消失；纯英文行、纯中文行都正常。

### 根因
按"样式相同的连续字符"分run渲染时，宽字符分支先 `run_style.take()` 再 flush——
take 把样式置 None，flush 判定"无样式"直接把累积的文本丢弃。

### 修复
宽字符分支**先 flush（带原样式）再单独绘制宽字符**；并修正宽字符后 `run_col` 需 +2
（跟随的 spacer 格被 skip，不修正会导致后续文本左移一格）。

### 关键点
中英混排是终端渲染的必测路径；纯英文/纯中文各自正常不代表混排正常。
回归方法：抓取真实 PTY 字节流回放进网格模型断言（XXSSHG_PTY_DUMP / 回放测试）。

---

## egui 终端：文字与光标步进不一致导致光标"漂移"

### 问题
光标块与文字错位，来回移动光标/放大字号后尤其明显。

### 根因（两层）
1. 格子宽度用 `glyph_width('M')`——是**墨迹宽度**（含边距的 advance 才是排版步进），
   文字按 advance 排、光标按墨迹宽走格子，误差沿行累积。
2. 即使改用排版步进测量，布局引擎与绝对格子坐标仍可能有微小出入。

### 修复
**彻底放弃整行连排，每个字符直接画在自己格子的绝对坐标上**（等宽终端本来就是网格）。
文字与光标同源，机制上不可能错位。性能：只画非空格格 + 仅在有输出时重绘，实测无压力。

### 关键点
行高也不能拍脑袋（1.25×字号），用 `fonts.row_height(font_id)`（字体度量）；
否则行间渗墨、光标块与文字错位随字号放大。

---

## egui 终端：Windows IME 中文输入

### 问题链（按发现顺序）
1. 候选框不出现 → egui 默认不给窗口开 IME，需要
   `ctx.send_viewport_cmd(ViewportCommand::IMEAllowed(true))`（聚焦终端时开、失焦时关），
   并用 `IMERect` 把组词窗钉到光标处。
2. 上屏中文进不去 → IME 提交走 `Event::Ime(ImeEvent::Commit)`，不是 `Event::Text`，两个都要处理。
3. 拼音编辑时删掉已输入文字 → **egui 只在"自家 TextEdit 聚焦"时才过滤被 IME 接管的按键**；
   原生焦点控件必须自己跟踪组词状态（Preedit 非空 = composing），组词期间丢弃所有
   Key/Text 事件。注意同一帧内 Key 事件排在 Preedit 之前，需先扫描 Preedit 再处理按键。

### 正确的组词体验
把 Preedit 文本**内联渲染在光标处**（真实终端的做法）：用户能看到拼音、能退格编辑，
空格上屏发中文、回车上屏发原始字母。字体回退（CJK fallback FontData）+ 组词补偿一起做。

### 关键点
不同输入法事件路径有差异，换输入法后必须重测；测试时先确认跑的是最新编译产物
（标题栏带 build hash 就是为此）。

---

## russh/ConPTY：主机指纹与本地终端

### 指纹信任持久化
交互确认接受指纹后写入 `~/.xxssh/known_hosts`（OpenSSH 格式）。注意 russh 的
`learn_known_hosts_path` **只追加不替换**：接受变更密钥时必须先删除该 host 旧条目
（用 `known_host_keys_path` 拿行号过滤重写），否则之后每次连接都报 KeyChanged。

### ConPTY 本地终端（portable-pty）
- 会话句柄适配成与 SSH 相同的 SessionHandle 形状，终端控件零改动复用。
- **slave 句柄必须保活到会话结束**（Windows 上 drop slave 会弄坏 master 写入，wezterm#4206）。
- **ConPTY 启动握手**：conhost 发 `ESC[6n` 并阻塞等待终端应答后才继续交付输出——
  终端模型（alacritty）会自动应答，测试裸通道必须手动应答，否则子进程卡死在启动。
- ⚠️ **Windows 26200（insider）输入注入回归**：向 ConPTY input 管道写入成功（WriteFile Ok）
  但按键不达子进程；plain/win32-input-mode 编码/UTF-16/成对 down-up/9001l/换 crate 版本
  全部无效；微软自家 WT 正常（microsoft/terminal#19153 同类）。稳定版待验证。
- clink（cmd AutoRun 注入）在 ConPTY 下自动生效，无需额外工作。

---

## 仙缘渡发布（GUI 变体挂同一卡片）

### 模式
GUI 变体作为**同产品的额外平台**发布（如 xxdmg→xxdm）：PRODUCT_ID 用主产品 id，
`PLATFORM = "Windows GUI"`，版本号独立（GUI 自己的 0.1.x，与 CLI 无关）。
不要建独立产品卡片。

### API 要点
- 登录：POST /api/admin/auth（topget）；产品元数据：POST（新建）/PUT（更新，body 带 id+字段即可）
- 图标：POST /api/admin/upload?type=icon；文档：action=addDoc/updateDoc（先 GET 查 doc id）
- 版本：action=addVersion → upload(type=package&versionId=) → action=updateVersion（sha256+isLatest）
- **删除单版本**：DELETE action=version&confirm=DELETE-VERSION
- **删除整个产品**：DELETE action=deleteProduct&id=X&confirm=DELETE-PRODUCT（连版本/文件/docs 全删）
- 安装端点（/install/<id>.ps1）按产品 id 生成，GUI 变体没有（用户从卡片直接下载），与 xxdmg 一致

### 踩坑
- 发布脚本的 Verify/横幅字符串是硬编码的（复制自别的项目），改完脚本要全局搜一遍旧产品名，
  否则"验证输出"会误导排查方向（实际发布是对的，验证打印的是别家卡片）。
- 发布脚本必须 UTF-8 **BOM**（PowerShell 5.x 无 BOM 按 GBK 读中文乱码）。
- 新产品先 DryRun（-DryRun 参数）再正式发布；二进制要有 --version（安装脚本用它判断是否重下）。
- Cargo.toml 版本号必须与发布版本一致 + touch src/main.rs 强制重编（build hash 才是新的）。

---

## 安全：测试凭据与 git 历史

- 测试服务器地址/密码**绝不硬编码**——E2E 测试一律环境变量注入（XXSSHG_TEST_HOST/USER/PASS），
  不设置则跳过。曾把 root 密码写进测试源码并随提交进入历史。
- 清理用 `git filter-repo --replace-text`（filter-branch 的 tree-filter+sed 在 Windows 下
  会静默失败——历史哈希变了但内容没换，必须用 grep 复核）。清理后 reflog expire + gc，
  并对 `git log --all -p` 全文 grep 复核为 0 才算完成。
- 微软系统字体（Consolas/msyh）只能运行时从用户系统加载，**不得打包分发**；
  要内置字体选 OFL/MIT 授权的（Cascadia Code 微软官方 MIT）。

---

## 调试方法论（这次会话沉淀）

1. **字节流仲裁**：UI 争议（光标/渲染/回显）用 XXSSHG_PTY_DUMP 抓真实字节流，
   离线回放进网格模型断言——把"看起来不对"变成可断言的字节问题。
2. **无头自动化**：XXSSHG_AUTOCONNECT=名字 启动即连，配合 RUST_LOG 让"连不上"类问题
   不依赖手点即可复现。
3. **先量测再改**：截图逐像素测量（文字步进 vs 光标步进）比反复猜快得多；
   本轮 6% 步进偏差就是量出来的。
4. **每个修复核对编译产物**：文本替换可能静默失败（锚点不匹配），改完必须
   grep 确认落进源码 + 重新编译 + 让用户重启验证。

---

## 2026-09（v0.3.0→v0.5.0）：SFTP 成熟化 / 重连 / 诊断 / 自我更新

### 状态守卫标志必须"闭环"

**问题**：SFTP 首次列表后双击进目录无反应、传输完成后列表不刷新、删除后不更新——"面板点不动"。

**根因**：`spawn_refresh_remote` 入口的 `busy` 守卫置 true 后，**没有任何路径把它复位**（列表结果到达时不清理）。首屏之后所有刷新请求都被守卫吞掉；新建文件夹还额外发一条"空列表"消息把面板清空。

**关键点**：任何"进行中"标志必须与它的完成/失败路径成对审计——列出所有异步出口，确认每条都会走到复位点。守卫拦截是静默失败，比崩溃更难发现；给拦截加一行日志能在首轮排查就暴露。

---

### 引擎参数语义：调用层没拼文件名，单文件传输全挂

**问题**：单文件上传/下载 100% 失败，文件夹传输却正常。

**根因**：`upload_file/download_file` 接收"完整目标路径"，但调用层把**目标目录**直接传了进去（没 join 文件名）。递归函数内部自己拼名，所以只有目录能跑通。

**关键点**：引擎函数"接收文件还是目录"必须在签名/文档里唯一化；拼名逻辑下沉到一个入口（后来的 `free_local_name/free_remote_name`），让"目录+文件名→路径"只有一种写法。

---

### 同产品卡多构建：版本选择必须先过滤自己的平台

**问题**：`--update` 冒烟测试直接报"no Windows GUI entry at v0.5.2"——商店 GUI 明明有 0.4.0。

**根因**：xxsshg 与 xxssh TUI 挂同一张产品卡，**版本号独立推进**（TUI 已 0.5.2，GUI 0.4.0）。照搬 xxssh 的"全平台最高 isLatest"选法，选出来的是 TUI 的版本号，再按平台找条目自然找不到。

**修复**：先过滤 platform 含 `windows+gui` 的条目再取最高。普通 "Windows" 条目是 TUI，永不匹配。

**关键点**：复用协议时，"产品卡构成"变了选法就得重审；冒烟测试打真实商店一次就抓到，比任何纸面审查都快。

---

### winit 图标：一张图喂 16px 标题栏 + 任务栏

**问题**：`>SSH` 字标图标在标题栏 16px 下糊成一团。

**根因**：winit 把 egui 的单一 `IconData` 同时用作 ICON_SMALL（16px）和 ICON_BIG（任务栏），由系统缩放——字标在任何缩放下都不可读。

**修复**：按尺寸分流——窗口 PNG 用无字简化形（深色方块 + 矢量粗描边 chevron + 白色光标条），exe ICO 逐尺寸生成（≥64 全设计，≤48 简化形）。

**附带教训**：
- 小尺寸**字形墨迹不可靠**：Consolas 的 ">" 墨迹只有字号的一小半，32px 下小得像点；改手绘矢量折线（圆头粗描边）。
- 简化形用 4x 超采样 + LANCZOS 缩小，边缘干净。
- **期望值不能现编**：sha256 测试的期望摘要必须用独立工具现算（PowerShell），凭"印象"写必错。
- Windows 图标缓存会导致"改了没变化"的错觉；标题栏/任务栏随新进程刷新，资源管理器要重启 explorer。

---

### russh 断线真因：`Handler::disconnected` 是唯一通道

**问题**：会话莫名关闭，页签只显示"connection lost"——channel.wait() 返回 None 时不携带任何原因，russh 内部的 KeepaliveTimeout / 服务器 DISCONNECT 原因串全部丢失。

**修复**：实现 `client::Handler::disconnected` 钩子（服务器 DISCONNECT 带原因串；内部错误如 KeepaliveTimeout 以 `DisconnectReason::Error` 到达），把原因存入共享槽；会话任务结束时输出 forensic 行：`reason + cause + uptime + idle`。

**取证解读法**（写进用户文档了）：
- `cause=KeepaliveTimeout` 且 `idle` 约 60~80s → 链路静默死亡（断网/睡眠/NAT 失效），保活探测 4 轮判死；
- `server sent DISCONNECT #N: 消息` → 服务器主动踢，看消息与断开码；
- `idle≈uptime` → 整个会话零交互（心跳一直在往返）。
- 实测 xhw 案例即第一种：5 小时空闲后 KeepaliveTimeout，OS 无睡眠/网络事件 → 指向本机网络路径（未定论）。

**关键点**：库的"完成信号"（None/Err）与"原因"经常分属两层，接库时先把原因钩子接出来，否则排查只能靠猜。

---

### 失败分支的日志覆盖与成功分支同等重要

**问题**：tk8 五次连接全部失败，日志只有 5 行 connecting、0 行原因——握手/认证失败路径没接日志。

**修复**：握手超时/握手错误/认证失败全部落盘 session-debug.log（auth 失败连 AuthErr 枚举都要补 Debug derive 才能打印）。

**关键点**：加日志时按"连接状态机"逐状态核对：connecting/authenticated/transport closed/session end/握手失败/认证失败，缺哪个补哪个。

---

### 手抄算法必须配已知答案测试

update.rs 内联 sha256 抄自 xxssh。第一遍我凭记忆重写了压缩轮（写成了错误的混合式），**没有测试的话 sha256 校验就是摆设**（坏哈希会让所有下载校验失败或形同虚设）。复制后立即补三条已知向量（空串 / "abc" / 576 字节多块），期望值用 PowerShell 独立计算。多块路径必须覆盖（只测空串和 "abc" 不会走到 64 字节以上的分块逻辑）。

---

### 运行中的 exe 锁死 release 构建：用户"以为更新了"

Windows 下运行中的 exe 不可写，`cargo build --release` 链接阶段报 os error 5——本会话踩了四次。更糟的是用户以为磁盘上是新版（实际还是旧的），白测一轮。

**处置**：构建失败立即明确告知"磁盘上仍是旧版"，请用户关闭程序后重编并当场跑 `--version` 核对 build hash；发布脚本跑之前先确认没有运行中的实例。proc.md 速查已加这条。

---

### egui：静止的指针不产生重绘

拖拽选择越界自动滚动第一版"只滚一格就停"：指针停在边缘不动时没有输入事件，egui 不重绘，每帧逻辑自然不跑。**自动滚动这类"按帧推进"的逻辑必须显式 `ctx.request_repaint()`**（在判断到越界的分支里调用）。

---

### UI 反馈闭环：异步操作要"能说清结果"

"进度条到 100%"不等于完成反馈——用户不知道成败、数量、耗时。引擎四个传输函数的返回值从 `u64` 升级为 `TransferStats{files,bytes,skipped}`，UI 才能写出"✓ 上传 photos：12 个文件，48.6 MB，22.4 秒，跳过 2 个"。**引擎返回值的设计决定 UI 能说什么**；加"跳过计数"直接支撑了冲突策略的日志行。成果行统一 ✓/✗ 前缀 + stick_to_bottom 自动滚动，用户不再需要去文件列表核对。

---

## 2026-09（续）：更新器实战与 egui 陷阱补遗

### egui：`Window::open(false)` 是"隐藏整个窗口"，不是"隐藏关闭按钮"

更新对话框想表达"下载中禁止关闭"，写成 `open=false`——结果整个对话框（含进度条）在下载期间消失，观感是"弹窗转瞬即逝"。要禁关闭仍显示窗口：**不挂 `.open()` 即可**（无 X 按钮）。egui 的 open 是三态语义：`Some(true)` 显示带 X / `Some(false)` 隐藏 / 不设置显示无 X。

### 覆盖引擎内部顺序会毁掉调用方的"自然顺序"

`list_dir` 内部图方便按名称排序，结果三态排序的第三态（取消排序、回自然顺序）重新拉列表后**看起来和名称排序一模一样**。修复：引擎不做任何排序，顺序决定权交还调用方。教训：引擎/IO 层不要"顺手"做呈现层的事——你顺手排的序，就是调用方永远拿不到的原始数据。

### 自更新流程的现场取证法

文件系统就是更新流程的日志：
- `<exe>.new` 存在且 0 字节 → 死在下载阶段（本轮真因：连接慢/卡 + 单次尝试）
- `<exe>.new` 存在且大小正常 → 死在校验或替换阶段
- `<exe>.old` 存在 → 替换已成功，只是清理没跑成（运行中进程锁住旧镜像，延迟删除必然失败）
- 都不存在且版本没变 → 死在检查阶段（网络/API）

修复相应为：失败清理 .new、重试 3 次、启动时清扫 .old。

### 延迟删除 vs 运行中进程锁

`ping -n 3 & del` 式的延迟清理假设"2 秒后程序已退出"——GUI 里用户可能一直开着程序，删除必然失败且无日志。凡"等程序退出后清理"的模式，可靠做法是**下次启动时清理**，而不是赌用户恰好退了。

### 观感问题也是问题

"窗口自动关闭、重开显示已是最新"——流程 100% 正确，用户依然迷惑。反馈闭环不仅指结果数据，还指**过程可见性**：看不见的下载等于没在下载。修复后（进度条全程可见）这类迷惑自然消失。

---

## 2026-09（续二）：同卡自更新连锁事故与 CI 取包

### 同卡多构建：自更新的版本选择必须平台作用域（两构建双向验证）

xxsshg 修过的"全平台最高 isLatest 选到别人版本号"的 bug，在 xxssh TUI 上以镜像形式复发：GUI 0.6.3 > TUI 0.5.2，TUI 的 `--update` 解析出 0.6.3 后找不到 Linux 条目而报错。**同一张产品卡上挂多个构建时，每个构建的自更新都必须先按自己的平台过滤再取最高**；两边的过滤还要互斥（TUI 排除 "GUI" 平台名）。这次是写完 xxsshg 修复后、TUI 用户实测报错才补的 TUI 侧——同卡发布模式下这是成对出现的约束，改一边要立刻审另一边。

### 发布脚本的"清理旧版本"默认跨平台是地雷

publish-0.5.3.ps1（复制自 0.5.2 旧模板）的清理段删光了其他平台版本——Linux ARM64/macOS 0.5.2 和刚发布的 Windows GUI 0.6.3 一起没了。此前在 xxsshg 清理脚本上记过同样的坑，却没审 TUI 脚本。

**教训与处置**：
- 跑任何发布脚本前，审计其清理段的**作用域**（本次事故就是没通读 0.5.2 脚本全貌）；
- 清理脚本一律做成"平台 + 版本"双参数的限定版（cleanup-tui-platform.py）；
- 事故取证：被删条目可从发布历史推断（记得发过什么），恢复靠重发布（二进制可重建的走构建，不可重建的走 CI/外部机器）。

### 私有仓库的 GitHub API 三件事

1. 匿名访问 404（仓库私有），令牌从 `git credential fill` 取（git 推送用的凭据就是它）；
2. 查询类调用带 `Authorization: token` 头即可；
3. **资产下载必须两步**：先请求 assets 端点拿 302 的签名 Location（S3 预签名 URL 自带授权），再对 Location 裸拉——curl 跨主机重定向会剥离 Authorization 头，直接 `-L` 会拿到 404；查询参数式 `?access_token=` 已被 GitHub 停用（400）。

### 慢速大文件下载：签名 URL 会过期 → 循环断点续传

GitHub Release 的 S3 签名 URL 带一小时有效期，慢速链路（~140KB/s）下一次拉不完就 403。模式：循环「取新签名 URL → `curl --continue-at -` 断点续传 → 校验文件大小」，直到字节数达标。本次 18.7MB 拉了三轮。

### 多平台构建找 CI，不要手工拼工具链

xxssh 的四平台产物一直在 GitHub Actions 构建：推 `v*` tag 触发 release.yml（Windows / Linux x64 musl / Linux ARM64 musl / macOS universal lipo，产物挂 GitHub Release），ARM64 单独补发用 build-arm64.yml（workflow_dispatch）。本地 zigbuild 能救急（本次 ARM64 就是它重编的），但常规发版走 CI 才是正道。**接手项目先看 .github/workflows**——这次是凭老记忆说"macOS 得用真机"，被用户一句"难道不是在 github 上编译吗"纠正。

---

## 2026-09（续三）：渲染顺序 / 缺字形 / 补丁断言

### "快速跳过"优化必须放在可观察工作之后

**问题**：彩色运行段（apt 进度条、表头）里每个空格位置留一个默认背景的洞。

**根因**：绘制循环里"空白格快速跳过"（`ch == ' ' → continue`）写在**背景填充之前**——空格单元格直接跳过整格绘制，其背景色从未上屏。反显（INVERSE）的空格因条件不含反而正常，于是症状是"有的空格有色、有的没有"。

**修复**：背景填充提前到一切跳过之前；空白快速跳过只跳过字形绘制，且额外要求背景为默认色。

**关键点**：性能优化的跳过必须与渲染职责一起审计——"这格不需要画字"不等于"这格不需要画"。优化分支放在可观察工作之后，或为其单独保证正确性。

---

### 自定义符号前先查 UI 字体覆盖：⇅ 渲染成空心方块

服务器排序按钮用了 ⇅（U+21C5），UI 字体缺该字形，渲染成空心方块——用户看到的就是一个不知所云的框。修复：改用纯文字标签（排序 / 名称▲ / 名称▼）。

**关键点**：图标符号的可用性取决于运行时字体栈（内置字体 + 系统回退），随手用的 Unicode 符号可能在目标环境缺字。UI 符号选常见字符或直接用文字；也可以在启动时做字形覆盖检测。

---

### 字符串补丁必须断言：静默失败连环坑

一轮修改里连环踩了两次：python 脚本用 `str.replace` 打补丁，模式不匹配时**静默成功**（什么都不改也不报错）——一次导致新函数从未插入（按钮调用不存在的函数，编译才暴露），一次导致误删一行后另一行没恢复（CJK 回退字体注册丢失，中文回退到内置字体）。

**关键点**：所有基于文本替换的代码修改必须 `assert old in s`，写前写后做完整性断言（关键行存在、行数合理）；改完 grep 复核。静默失败的补丁比不改更危险——你以为改了。

---

### 决定性实验：写探针测试直接验证引擎行为

字体发虚调了几轮配置都不见效，最后写了一个探针测试：用 skrifa 对 Consolas 的 'M' 分别以三种 hinting 目标取轮廓并逐点比较——结论一目了然：Smooth 两种配置输出逐位相同（ClearType 字体设计上不做水平拟合），只有 Mono 目标产生网格拟合轮廓。配置怎么改都没用的原因、以及唯一有效的方向，一次实验全部确定。

**关键点**：当"改了配置没变化"时，写一个最小探针直接验证底层是否真的响应配置，比反复调参数快得多。期望值必须用独立工具现算，不能凭空编。

---

### 覆盖引擎内部顺序会毁掉调用方的语义

`list_dir` 图方便在引擎内按名称预排序，结果三态排序的第三态（取消排序、回自然顺序）重新拉列表后与名称排序一模一样——引擎把调用方需要的"原始顺序"信息丢掉了。修复：引擎不做任何排序，顺序决定权交还调用方。引擎/IO 层不要"顺手"做呈现层的事。

---

## 2026-09（续四）：同卡自更新污染事故的取证与再认识（v0.8.7 会话）

### 修复只保护新版本：存量旧二进制是长期污染源，且事故形态会随数据演化

xxssh TUI 自更新的平台作用域修复（dce7b84）随 v0.5.3 发布时，故障表现是**报错退出**（"No matching version at v0.6.3"）——无害形态。此后 GUI 版本线独立推进到 0.8.x，同一段旧代码（≤0.5.2 存量机器上的二进制，改不掉了）的表现变成了**静默装错**：全平台最高 isLatest 解析出 GUI 0.8.7，而旧平台匹配只要求平台名"含 windows"（"Windows GUI" 同样命中），于是下载 xxsshg.exe 覆盖 xxssh.exe，sha256 对着 GUI 记录校验自然通过。用户观感：升级 xxssh 后运行成了 xxsshg。

**教训**：
- 发布时记录的"故障表现"是当时数据的函数，不是 bug 的本性。同卡多构建下，版本号相对位置一变，同一 bug 可能从"报错"漂移成"静默污染"——对存量旧二进制里的已知缺陷要按"现在线上数据再跑一遍会怎样"重新评估，而不是引用修复时的结论。
- 已发布二进制无法修补，渠道兜底是唯一手段：受影响机器重跑 install 脚本（服务端脚本指向的文件必须始终正确——本次逐渠道验证过）。存量风险要在发布记录里持续挂着（proc.md 2026-09-05 与 2026-09-30 两条"遗留"互相对应）。
- 修复这类约束要成对审：TUI 排除 "GUI"、GUI 要求 "windows+gui" 双匹配——本会话顺手复核了 GUI 侧，安全。

### 升级/安装类事故的四步取证链

用户报"升级后成了另一个程序"时，先别怀疑刚做的发布，按链条逐环排除：

1. **查服务端记录**：公开 API 各版本条目的 platform/file/sha256 指向是否正确（本次正确）；
2. **验文件正身**：把记录指向的文件真下载下来，sha256 与记录比对 + 直接运行 `--version`——"记录对"不等于"文件对"，反之亦然（本次文件与记录均正确）；
3. **逐渠道过一遍**：install 脚本的 URL+sha、网页下载按钮、各端更新器的平台过滤（本次全部干净）；
4. **用旧算法对线上数据离线模拟**：把存量旧版本二进制里的选版逻辑用脚本复刻，喂当前 API 数据——本次复现出"解析 0.8.7 → 选中 Windows GUI → xxsshg.exe"，不依赖用户机器就钉死了真因。

每一步排除一批假设；第 4 步最有决定性——它证明了"现行服务端没错"与"用户被污染"可以同时成立，矛盾指向用户机器上的旧代码。

### 构建嵌入 git 哈希时：先提交，再构建

build.rs 在编译期把 `git rev-parse` 短哈希嵌进二进制。未提交就构建，产物带的是上一个提交的哈希——版本核对、事故取证时会把人引向错误的代码版本。流程顺序：改版本号 → **commit** → touch main.rs 强制重编 → `--version` 核对"版本+哈希"都新 → 再发布。

### 终端整缓冲区提取（复制缓冲区）的设计点

从 alacritty grid 提取全部文本（回滚+视口）：`topmost_line()..=bottommost_line()` 遍历，行内规则与选区提取一致（跳过 WIDE_CHAR_SPACER、裁行尾空格）；**丢弃缓冲区尾部空行**是必要的——空闲提示符下视口大半是空行，不裁就是复制一屏空行。测试用"30 行灌进 24 行视口（前 6 行进回滚区）"断言首尾与行数，一个用例同时覆盖回滚区遍历与尾部裁剪。

### 用 bash heredoc 写含反斜杠的 Rust 测试字面量会静默写错

`cat >> file << 'EOF'` 追加 Rust 代码时，源码里的 `\033` 会被我按意图写成两层，但实际落盘内容容易丢一层变成 `\033`——在 Rust 字符串里这是合法的（`\0` = NUL 转义），得到 NUL+"33"，编译通过、断言静默失败且报错打印看不出差别。规则：往 .rs 文件写含反斜杠的字面量（`\x1b`、`\`、`\033`），一律走 Edit 工具，不走 heredoc。
