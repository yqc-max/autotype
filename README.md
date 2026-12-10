# autotype · 强制模拟手动键入（macOS / Windows）

> 给一段文本，倒计时结束后逐字「敲」进当前输入框。默认不经过剪贴板，所以网页的「禁止粘贴」拦不住它。

`autotype` 是一个**本地小工具**：它把文本拆成单个字符，用系统级键盘事件一个一个字地送进当前焦点窗口。
在网页看来，这和真人敲键盘没有区别 —— 不依赖剪贴板、浏览器插件、也不碰网页的任何接口。

最初是为了在拦截粘贴的在线作业 / 练习页面里输入长段文字而写的，也可以用来省掉任何重复打字的时间。

同一套思路做了**两套原生实现**，命令行参数、三种输入方式、退出码和安全保护完全一致：

| | **macOS** | **Windows** |
|---|---|---|
| 版本 | 2.2.0 | 1.0.0 |
| 双击入口 | `启动.command` | `启动.cmd` |
| 命令行入口 | `bin/autotype` | `autotype.cmd` |
| 输入引擎 | `CGEvent` + `keyboardSetUnicodeString` | `SendInput` + `KEYEVENTF_UNICODE` |
| 实现 | Swift 单文件 | PowerShell 5.1 + 内嵌 P/Invoke |
| 依赖 | Xcode Command Line Tools | **无**（系统自带 PowerShell 即可） |
| 授权 | 「辅助功能」里勾选终端 | 不需要；只受 UIPI 提权限制 |
| 首次运行 | 自动编译引擎，约 20~40 秒 | 秒开，无需编译 |
| 自检 | `--check`：权限 / 安全输入 / 前台应用 | `--check`：提权 / 前台窗口 / 输入法 |
| 系统要求 | macOS 11+ | Windows 10 / 11 |

---

## 特性

- **三种输入方式**：逐字 Unicode、剪贴板粘贴、物理按键，逐级兜底
- **默认绕过「禁止粘贴」**：不写入剪贴板，不发送 `Cmd+V` / `Ctrl+V`
- **中文 / emoji / 换行**：按字符簇拆分，代理对不会被拆坏
- **长文本进度显示**：每 50 个字符刷新一次
- **剪贴板保护**：粘贴模式先快照、结束后还原（macOS 整块 `NSPasteboard`；Windows 内存型格式：文本 / HTML / RTF / 文件列表 / DIB）
- **焦点保护**：倒计时结束时如果焦点还在终端，直接取消，避免文本被当成命令执行
- **一键自检**：`--check` 直接报告权限、前台应用、输入状态，排障不用猜
- **原样输入**：`--raw` 保留首尾空白与缩进，方便贴代码片段
- **参数健全**：`--delay nan`、`--interval 9000` 这类输入以退出码 `2` 结束，不会崩溃
- **双击即用**：交互菜单 + 首次运行自动准备环境

两边的独有加分项：

| macOS 独有 | Windows 独有 |
|---|---|
| 检测**安全输入**（Secure Input）：密码框等场景会吞按键，自检直接告诉你 | **提权保护**：目标窗口是管理员权限时提前拦截（UIPI），而不是静默失败 |
| 通用二进制：`make universal` 一次产出 Intel + Apple Silicon | **单键菜单**：按一下数字就生效；`Ctrl+C` / `Esc` 优雅退出 |
| `--check` 会读出当前**焦点元素**（如 `AXTextField`） | **编码自适应**：UTF-8 / UTF-8 BOM / UTF-16 BOM / GBK 兜底 |
|  | **零安装**：不需要编译器、SDK、运行时、第三方模块 |

---

## 30 秒上手

### macOS

1. `git clone` 或下载本仓库。
2. **双击 `启动.command`** —— 首次会自动编译输入引擎（20~40 秒）。
   - 若提示「无法打开，因为来自身份不明的开发者」：在文件上**右键 → 打开**。
3. 按菜单选择：文本来源 → 输入方式 → 准备时间。
4. 授权「辅助功能」（只需一次）：系统设置 → 隐私与安全性 → 辅助功能 → 勾选你正在用的终端。
   勾选后**完全退出终端**（`Cmd+Q`）再重新运行。
5. 点进目标输入框，不要动鼠标键盘，倒计时结束自动开始。

### Windows

1. `git clone` 或下载本仓库。
2. **双击 `启动.cmd`** —— 秒开，无需编译。
   - 若 SmartScreen 提示「Windows 已保护你的电脑」：点「更多信息 → 仍要运行」。
3. 按菜单选择：文本来源 → 输入方式 → 准备时间。
   直接按数字键即可（不用回车）；回车 = 取默认值；`Ctrl+C` / `Esc` 退出。
4. 点进目标输入框，不要动鼠标键盘，倒计时结束自动开始。
   - 只有要输入到**管理员窗口**时，才需要右键 `启动.cmd` →「以管理员身份运行」。

### 运行效果

```text
macOS                                    Windows
⏳ 5 秒后开始… 现在把光标点进目标输入框    ⏳ 5 秒后开始… 现在把光标点进目标输入框
🎯 目标窗口：Google Chrome                ▶ 目标窗口：chrome（普通权限）
✍ 已输入 50/681 个字符…                  ✍ 已输入 50/681 ...
✅ 完成：已逐字输入 681 个字符。           ✅ 完成：已逐字输入 681 个字符。
```

### 文本放在哪里？

- 默认读取同目录的 **`文本.txt`**；
- 没有 `文本.txt` 时，会使用仓库自带的 **`文本示例.txt`**；
- `文本.txt` 已加入 `.gitignore`，**不会**被提交到 GitHub，可以放心放自己的内容；
- Windows 版菜单第 2 项可以直接用**记事本**写 / 粘贴一段临时文本（保存后关闭窗口，不会留下文件）。

---

## 三种输入方式

| 方式 | 原理 | 适用场景 | 注意 |
|---|---|---|---|
| `unicode`（默认） | 逐字符投递 Unicode 键盘事件（macOS `CGEvent` / Windows `SendInput`） | 绝大多数网页输入框，可绕过禁止粘贴 | 每字默认间隔 30ms |
| `paste` | 写入剪贴板 + `Cmd+V` / `Ctrl+V` | 文本很长、前一种不稳定 | 网站禁用粘贴时无效；结束后还原剪贴板 |
| `keycodes` | 用物理按键（虚拟键 + 扫描码）模拟 | 前两种都失效时的最底层兜底 | 只支持当前键盘布局打得出的字符，详见下 |

**建议顺序**：先用 `unicode` 中速（30ms）试一句短文本；丢字就换慢速（90ms）；还不行再换 `paste`。

两种「兜底」方式的差别：

- `unicode` 不关心键盘布局，任何字符都能送进去，但个别输入框（做输入法组合、防抖校验的）会吞字；
- `keycodes` 最像真人按键盘：
  - **macOS**：用内置 US ANSI 键位表，**不跟随**系统键盘布局，AZERTY / Dvorak 下字母会错位，且仅支持 ASCII；
  - **Windows**：用 `VkKeyScan` 查当前布局，**跟随**系统键盘布局；需要 `Ctrl` / `Alt` 组合的字符会被主动跳过（避免误触快捷键），跳过的字符会在结束时报告。

---

## 命令行用法

```bash
# macOS
./bin/autotype --file 文本.txt --delay 5              # 逐字，默认 30ms/字
./bin/autotype --file 文本.txt --interval 90          # 慢速
./bin/autotype --file 文本.txt --mode paste           # 剪贴板粘贴
./bin/autotype --file 文本.txt --mode keycodes        # 物理按键
./bin/autotype --file 文本.txt --enter                # 输完按回车
./bin/autotype --file 文本.txt --dry-run              # 只预览，不发送按键
./bin/autotype --file 代码片段.txt --raw              # 保留缩进和首尾空行
./bin/autotype --check                                # 自检
./bin/autotype --text "Hello" --delay 3
```

```bat
:: Windows
autotype --file 文本.txt --delay 5              :: 逐字，默认 30ms/字
autotype --file 文本.txt --interval 90          :: 慢速
autotype --file 文本.txt --mode paste           :: 剪贴板粘贴
autotype --file 文本.txt --mode keycodes        :: 物理按键
autotype --file 文本.txt --enter                :: 输完按回车
autotype --file 文本.txt --dry-run              :: 只预览，不发送按键
autotype --file 代码片段.txt --raw              :: 保留缩进和首尾空行
autotype --check                                :: 自检
autotype --text "Hello" --delay 3
```

| 参数 | 默认 | 说明 |
|---|---|---|
| `--text <文本>` | — | 直接指定文本 |
| `--file <路径>` | — | 从文件读取（与 `--text` 互斥；都不给则读标准输入） |
| `--mode <方式>` | `unicode` | `unicode` / `paste` / `keycodes`（Windows 上 `key` 是别名） |
| `--delay <秒>` | `5` | 开始前的准备时间，`0`~`3600` |
| `--interval <毫秒>` | `30` | 逐字模式每字间隔，`0`~`5000` |
| `--cps <字符/秒>` | — | 用速度代替 `--interval`（兼容旧参数） |
| `--enter` | 关 | 输完再按一次回车 |
| `--raw` | 关 | 保留首尾空白/缩进，不清理、不 trim |
| `--dry-run` | 关 | 只打印内容与字符数，不发送按键 |
| `--check` | 关 | 自检，不输入内容（输出项两平台不同，见上表） |
| `--force` | 关 | 即使焦点在终端也照常输入（**危险**，仅供调试） |
| `--menu` | 关 | 交互菜单（**仅 Windows**，`启动.cmd` 用的就是它） |
| `--version`, `-v` | — | 显示版本 |
| `--help`, `-h` | — | 显示帮助 |

**退出码**

| 码 | 含义 |
|---|---|
| `0` | 成功 |
| `2` | 参数或文件错误 |
| `3` | 无法注入按键：**macOS** = 缺少辅助功能权限；**Windows** = 目标窗口提权（UIPI）不匹配 |
| `4` | 焦点仍在终端，已取消 |

> Windows 版还多做一件事：文件编码自适应。UTF-8 / UTF-8 BOM / UTF-16 BOM 自动识别，
> 都不是时退回系统本地编码（简中 = GBK）并打印一条警告。

---

## 常见问题

### 通用

| 现象 | 处理 |
|---|---|
| 只出现几个字就没了 | 换方式 `2`（慢速 90ms），一次一个字地喂 |
| 完全没有字出现 | ① 先跑 `--check`；② 看下面的「平台专属」表；③ 准备时间太短，倒计时结束时焦点还没进输入框 → 设 8~10 秒 |
| 打进去又被清空 | 输入框有 JS 监听（例如必须处于录音状态才接受输入）。先手动点进去让它进入可输入状态，或换 `paste` |
| 中文变方块 / 问号 | 目标输入框字体或编码不支持，先只输入英文部分试试 |
| 提示「目标窗口仍然是终端」 | 这是安全保护：文本可能被终端当成命令执行。重新运行，并在倒计时内点进目标输入框 |
| 剪贴板被改成待输入文本 | 正常流程会自动还原；如果在粘贴后的 1 秒内强制结束进程，可能残留，手动复制回原内容即可 |
| 杀毒软件 / 系统提示可疑 | 工具确实在模拟键盘输入（Windows 用 `SendInput`，macOS 用 `CGEvent`），这是它的原理。源码都是单文件、全部可读，可先审阅再加白名单 |

**先用一句话做实验**：把文本临时改成 `abc123中文`，跑一遍看是否完整出现。确认通路没问题，再输入长文本。

**排障第一步**：直接跑 `--check`，它会打印权限 / 前台应用 / 输入状态。

### 仅 Windows

| 现象 | 处理 |
|---|---|
| 提示「目标窗口以管理员权限运行」 | Windows 的 UIPI 限制：普通权限的程序**无法**向提权窗口发送按键。右键 `启动.cmd` →「以管理员身份运行」，或在倒计时内切到普通窗口 |
| 提示「读不到前台窗口」 | 屏幕正处在 UAC 提示 / 锁屏 / 安全桌面上，按键一定送不进去。先完成或取消 UAC，再重试 |
| 中文变成别的字符 / 漏字 | 输入法处于中文组合状态。先按 `Shift` 或 `Ctrl+Space` 切到英文；`--check` 会报告输入法状态 |
| 出现 `: Terminate batch job (Y/N)?` | 这是 **cmd.exe** 的提示，不是本工具的：你在 `.cmd` 窗口里按了 `Ctrl+C`。菜单已接管 `Ctrl+C`（正常退出）；若想**复制**窗口文字，请用鼠标选中或 `Ctrl+Shift+C` |
| 菜单按了数字没反应 | 确认窗口是焦点窗口；输入被重定向（例如 `启动.cmd < nul`）时会自动退回「按回车」的逐行模式 |
| 提示「在此系统上禁止运行脚本」 | 用 `启动.cmd` / `autotype.cmd`（自带 `-ExecutionPolicy Bypass`），别直接右键运行 `.ps1` |
| 双击 `启动.cmd` 一闪而过 | 先看窗口里的报错，或在命令行跑 `autotype --check` 看详细信息 |
| 文本文件里的中文是乱码 | 文件不是 UTF-8。另存为 UTF-8 即可（GBK 有兜底，但会先警告） |

### 仅 macOS

| 现象 | 处理 |
|---|---|
| 勾选权限后仍无效 | **完全退出终端**（`Cmd+Q`）再重新运行；终端进程要重启才拿到新授权 |
| 变成一长串 `aaaa` / 乱码字母 | 旧版分块问题，v2 起已改逐字；仍出现就换慢速 |
| `--check` 报告「安全输入已开启」 | 密码框 / 某些安全软件打开了 Secure Input，系统会丢弃模拟按键。关掉那个窗口或退出对应应用 |
| 双击提示「无法打开」 | Gatekeeper 对未签名脚本的提示：右键 → 打开 |
| 找不到 `swiftc` | 终端执行 `xcode-select --install`，装完再双击 `启动.command` |

---

## 工作原理

两个平台是同一条链路，只是系统 API 不同：

```text
文本.txt
   │  按字符簇拆分（保留中文 / emoji / 换行），一次只送一个字符
   ▼
macOS: CGEvent + keyboardSetUnicodeString        Windows: SendInput + KEYEVENTF_UNICODE
   │  post(tap: .cghidEventTap)                   │  wScan = UTF-16 码元，wVk = 0
   ▼                                             ▼
macOS 事件系统                                   Windows 输入队列（csrss / win32k）
   └──────────────────┬──────────────────────────┘
                      ▼
            当前焦点输入框（浏览器 / 编辑器 / 任意 App）
```

- 不使用剪贴板、不注入 JavaScript、不修改网页，因此网页无法通过「粘贴事件被禁用」来拦截；
- 网页收到的是普通的 `keydown` / `keyup` / `input` 事件；
- 少数输入框会做防抖、输入法组合或业务状态校验，这时会表现为丢字，需要放慢速度或改用粘贴模式；
- 平台侧的硬限制：
  - macOS 需要**辅助功能**授权，否则系统静默丢弃模拟按键；`Secure Input` 开启时同样会被丢弃；
  - Windows 受 **UIPI**（用户界面特权隔离）约束，低权限进程不能向高权限窗口注入输入。

---

## 项目结构

两个仓库结构刻意保持一致（入口 → 逻辑 → 测试）：

```text
# macOS（Swift）
.
├── 启动.command        # 双击入口：环境检查 → 编译 → 交互菜单
├── src/main.swift      # 全部逻辑（参数解析 / 三种模式 / 权限与焦点保护 / 自检）
├── tests/cli_test.sh   # 命令行回归测试
├── .github/workflows/  # CI：构建 + 测试 + 启动脚本语法检查
├── 文本示例.txt         # 示例文本
├── 文本.txt             # 你自己的文本（.gitignore）
├── Makefile            # make build / universal / test / clean
└── bin/                # 编译产物（.gitignore）

# Windows（PowerShell）
.
├── 启动.cmd            # 双击入口：交互菜单（单键选择）
├── autotype.cmd        # 命令行入口
├── src/autotype.ps1    # 全部逻辑（参数解析 / 三种模式 / 安全保护 / 自检 / P/Invoke）
├── tests/cli_test.ps1  # 命令行回归测试
├── tests/run_tests.cmd # 测试入口（双击可跑）
├── .github/workflows/  # CI：windows-latest 跑测试 + 检查脚本编码
├── 文本示例.txt         # 示例文本
├── 文本.txt             # 你自己的文本（.gitignore）
├── .gitattributes      # .cmd 强制 CRLF（cmd.exe 需要）
└── .gitignore
```

> Windows 版的 `src/autotype.ps1` 与 `tests/cli_test.ps1` **必须保存为 UTF-8 with BOM**：
> PowerShell 5.1 在没有 BOM 时会按系统 ANSI 代码页解析脚本，中文会全部乱码。
> 同时 `.cmd` 一律**纯 ASCII + CRLF**（中文只放在 `.ps1` 里）。CI 会对这两点做硬性检查。

---

## 构建与测试

两边的测试都只跑 `--dry-run` / `--version` / `--help` / `--check` 和参数校验，
**不发送任何真实按键**，也不需要任何权限，所以能在 CI 里跑。

```bash
# macOS
make build        # 当前架构（首次双击 启动.command 也会自动构建）
make universal    # Intel + Apple Silicon 通用二进制（需要 macOS 13+ SDK）
make test         # 命令行回归测试
make clean        # 清理 bin/

# Windows（无需构建）
tests\run_tests.cmd
```

覆盖范围两边一致：参数范围校验（`nan` / `1e400` / 负数 / 超上限 / 互斥参数 / 空文本）、
字符簇计数（中英 emoji）、CRLF 归一化、BOM 剥离、默认 trim 与 `--raw`、`stdin` 读取。

---

## 平台差异对照

| 项目 | macOS 2.2.0 | Windows 1.0.0 |
|---|---|---|
| 输入引擎 | `CGEvent` + `keyboardSetUnicodeString` | `SendInput` + `KEYEVENTF_UNICODE` |
| 权限模型 | 「辅助功能」授权（系统设置里勾选终端） | 无需授权；仅 UIPI 提权限制 |
| 启动方式 | 双击 `启动.command`（bash + swiftc 首次编译） | 双击 `启动.cmd`（PowerShell，秒开） |
| 依赖 | Xcode Command Line Tools | 系统自带 PowerShell 5.1 / 7+ |
| 自检项 | 辅助功能 / 安全输入 / 前台应用 / 焦点元素 | 运行提权 / 前台窗口 / 目标提权 / 输入法 |
| 物理按键模式 | 内置 US ANSI 键位表，**不跟随**键盘布局，仅 ASCII | `VkKeyScan`，**跟随**系统键盘布局，跳过 Ctrl/Alt 组合 |
| 剪贴板还原 | `NSPasteboard` 全格式快照 | 全内存型格式快照（GDI 句柄型跳过） |
| 终端保护 | bundleID 白名单 | 进程名白名单（`cmd` / `powershell` / `WindowsTerminal` / `Code` …） |
| 退出码 3 的含义 | 缺少辅助功能权限 | 目标窗口提权（UIPI）不匹配 |
| 交互菜单 | `启动.command` 里的 bash 菜单（回车确认） | `启动.cmd` 调用 `--menu`，单键选择、接管 `Ctrl+C` |

参数名、三种模式的语义、文本清洗规则、`--raw` / `--dry-run` / `--force` 行为完全一致，
从 macOS 版迁过来的脚本基本不用改参数。

---

## 安全与隐私

- **纯本地运行**：不联网、不上传文本、没有遥测；
- **剪贴板可还原**：粘贴模式先快照、后恢复，快照只留在内存里，不落盘；
- **终端保护**：焦点仍在终端时拒绝输入，避免把文本当命令执行；
- **不改动系统设置**：macOS 只在缺权限时打开「辅助功能」设置页；Windows 不改执行策略、不写注册表、不加开机启动；
- **可审阅**：macOS 全部逻辑在 `src/main.swift`，Windows 全部逻辑在 `src/autotype.ps1`，各一个文件。

---

## 使用提醒

- 本工具只是一个「键盘输入器」，请只在**自己有权操作**的页面和输入框里使用；
- 如果是**计分、计入成绩的考试**，用自动输入代替自己作答可能违反学校规定，风险请自行判断；
- 用来省掉练习、作业里反复机械打字的时间，才是它更合适的用法。

---

## English

`autotype` is a tiny local tool that types a block of text into the currently focused input field, one character at
a time, using system-level keyboard events. Because the default mode never touches the clipboard, it bypasses web
pages that disable pasting.

There are two native implementations with an identical CLI (`--text` / `--file` / `--mode` / `--delay` / `--interval` /
`--cps` / `--enter` / `--raw` / `--dry-run` / `--check` / `--force`), the same three modes and the same exit codes
(`0` ok, `2` bad arguments, `3` cannot inject, `4` focus still in the terminal):

- **macOS 2.2.0** — Swift + `CGEvent`. Requires macOS 11+, Xcode Command Line Tools, and Accessibility permission for
  your terminal. Double-click `启动.command` (it compiles itself on first run).
- **Windows 1.0.0** — PowerShell 5.1 + `SendInput` (P/Invoke). Requires Windows 10/11 only; nothing to install, nothing
  to compile. Double-click `启动.cmd`.

Modes: `unicode` (default), `paste` (clipboard + `Cmd+V` / `Ctrl+V`, restores your clipboard), `keycodes` (real key
codes: a fixed US ANSI table on macOS, `VkKeyScan` — layout aware — on Windows).

Run `--check` first if nothing gets typed: on macOS it reports the Accessibility status, Secure Input, the frontmost app
and the focused element; on Windows it reports the elevation state, the foreground window, whether the target window is
elevated (UIPI blocks injection into elevated windows) and the IME state. `--raw` keeps leading/trailing whitespace,
and the test suites (`make test` on macOS, `tests\run_tests.cmd` on Windows) never send real keystrokes.

---

<p align="center"><sub>Made for the annoying text boxes that refuse to accept a paste.</sub></p>
