# Dotfiles

个人开发环境配置仓库。项目按“能力模块”组织，而不是按 dotfile 文件名堆放；各模块拥有清晰边界，并通过 Dotbot 统一安装。

## 项目结构

```text
dotfiles/
├── README.md
├── .gitignore
├── .install.conf.yaml
├── install
├── git/
│   ├── gitconfig
│   └── gitconfig.local.example
├── shell/
│   ├── common/
│   │   ├── path.sh
│   │   ├── aliases.sh
│   │   ├── functions.sh
│   │   ├── tools.sh
│   │   ├── git.sh
│   │   ├── tmux.sh
│   │   └── fzf.sh
│   ├── bash/
│   │   └── bashrc
│   ├── zsh/
│   │   └── zshrc
│   ├── setup.sh
│   └── local.example.sh
├── vim/
│   ├── vimrc
│   └── vim/
│       ├── after/
│       ├── autoload/
│       ├── colors/
│       └── plugin/
├── nvim/
│   ├── init.lua
│   └── lua/
│       ├── core/
│       ├── plugins/
│       └── config/
├── vscode/
│   ├── settings.json
│   ├── keybindings.json
│   ├── extensions.txt
│   └── vscodevimrc
├── tmux/
│   ├── tmux.conf
│   └── tmux.d/
│       ├── options.conf
│       ├── keymaps.conf
│       ├── copy-mode.conf
│       ├── status.conf
│       └── local.example.conf
├── agentic/
│   ├── AGENTS.md
│   ├── codex/
│   ├── claude/
│   ├── gemini/
│   ├── mcp/
│   ├── skills/
│   ├── prompts/
│   └── roles/
├── share/
│   ├── autoconf/
│   └── templates/
├── vendor/
│   └── dotbot/
└── scripts/
    ├── check.sh
    ├── doctor.sh
    └── update.sh
```

## 一级模块职责

| 模块 | 职责 |
| --- | --- |
| `git/` | Git 全局配置、Git 原生 alias 和本机配置示例。 |
| `shell/` | Bash、Zsh 环境以及可独立加载的 Shell 能力模块。 |
| `vim/` | 面向轻量或远程环境的传统 Vim 配置。 |
| `nvim/` | Neovim 的 Lua 配置、插件和编辑器行为。 |
| `vscode/` | VSCode 设置、快捷键、扩展清单及 VSCodeVim 配置。 |
| `tmux/` | tmux 选项、快捷键、复制模式和状态栏配置。 |
| `agentic/` | Codex、Claude、Gemini 等 Agent 的规则、技能、提示词和 MCP 配置。 |
| `share/` | 不属于单一工具的跨模块共享配置和模板。 |
| `vendor/` | 由 Git 子模块管理的第三方依赖；当前包含 Dotbot。 |
| `scripts/` | 仓库检查、环境诊断和更新脚本。 |

根目录中的 `install` 是统一安装入口，`.install.conf.yaml` 定义 Dotbot 的目录创建、清理和软链接规则。

## Shell 结构

### 入口层

- `shell/bash/bashrc`：Bash 专属初始化，并加载公共 Shell 模块。
- `shell/zsh/zshrc`：Zsh 专属初始化，并加载公共 Shell 模块。
- `shell/setup.sh`：安装命令行工具和环境依赖。
- `shell/local.example.sh`：本机私有环境变量和代理配置模板；真实本机配置不进入仓库。

### 公共能力模块

`shell/common/` 中的每个文件都是可单独加载的能力单元：

| 文件 | 职责 |
| --- | --- |
| `path.sh` | 管理通用 PATH，保证重复加载时不会重复添加路径。 |
| `aliases.sh` | 定义不属于特定工具的简单命令别名。 |
| `functions.sh` | 定义通用且无模块依赖的 Shell 函数。 |
| `tools.sh` | 配置 `bat`、`eza`、`rg`、`fd`、`uv` 等通用 CLI 工具。 |
| `git.sh` | 提供 Git 的 Shell alias 和交互函数。 |
| `tmux.sh` | 提供 tmux 会话创建、选择和连接函数。 |
| `fzf.sh` | 配置 fzf 自身、按键绑定和通用辅助函数。 |

## Shell 模块独立性约束

公共 Shell 模块必须保持零耦合：

1. 不 `source` 其他公共模块。
2. 不调用其他公共模块定义的函数。
3. 不依赖模块加载顺序。
4. 重复加载时不产生重复 PATH、重复初始化或错误。
5. 使用外部命令前通过 `command -v` 检查可用性。
6. 工具专属环境变量放在对应工具模块，不放入 `path.sh`。
7. 模块私有函数使用明确前缀，避免污染或命名冲突。
8. 任意模块被删除或禁用后，其他模块仍能正常加载。

Git 和 tmux 模块可以直接检测并调用 `fzf` 命令，但不能依赖 `fzf.sh` 中定义的函数；当 fzf 不存在时，应提供普通命令回退或安全跳过对应能力。

公共模块由 Bash 和 Zsh 入口统一发现和加载：

```sh
for module in "$HOME/.shell.d"/*.sh; do
    [ -r "$module" ] && . "$module"
done

unset module
```

每个模块都应能独立通过基础加载检查：

```sh
bash -c '. shell/common/path.sh'
bash -c '. shell/common/tools.sh'
bash -c '. shell/common/git.sh'
bash -c '. shell/common/tmux.sh'
bash -c '. shell/common/fzf.sh'
```

## 配置边界

- Git 原生 alias 放在 `git/gitconfig`；Git 的 Shell 快捷方式和交互函数放在 `shell/common/git.sh`。
- tmux 主配置只作为入口，具体能力拆分到 `tmux/tmux.d/`。
- 多个工具共同使用的配置放在 `share/`，单一工具配置不得放入该目录。
- 密钥、Token、公司邮箱、代理和机器专属路径不得提交到仓库。
- 私有配置使用仓库外的 `*.local` 文件，仓库仅提供 `*.example` 模板。
- `install` 负责首次安装，`scripts/doctor.sh` 负责诊断，`scripts/update.sh` 负责后续维护。
