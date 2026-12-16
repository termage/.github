<div align="center">

# termage

**Terminal tools for people who run coding agents.**

A multiplexer, a tmux setup and a workstation setup. Open source, Apache-2.0.

[Website](https://termage.github.io/) · [grofe](https://termage.github.io/grofe/) · [canopy](https://termage.github.io/canopy/) · [athome](https://termage.github.io/athome/)

</div>

---

## The tools

| Tool | What it is | Links |
|---|---|---|
| **[grofe](https://github.com/termage/grofe)**<br>[![release](https://img.shields.io/github/v/release/termage/grofe?color=076678)](https://github.com/termage/grofe/releases) | The agent-native tmux. A terminal multiplexer in Rust that speaks tmux, shows which coding agent is waiting on you, and brings your work back after a reboot. | [Site](https://termage.github.io/grofe/) · [Repo](https://github.com/termage/grofe) |
| **[canopy](https://github.com/termage/canopy)**<br>[![release](https://img.shields.io/github/v/release/termage/canopy?color=076678)](https://github.com/termage/canopy/releases) | A tmux and grofe setup for coding agents. Keys, status line and navigation; on tmux, each agent pane comes back in the same conversation after a reboot. Plain POSIX shell, reversible. | [Site](https://termage.github.io/canopy/) · [Repo](https://github.com/termage/canopy) |
| **[athome](https://github.com/termage/athome)**<br>[![release](https://img.shields.io/github/v/release/termage/athome?color=076678)](https://github.com/termage/athome/releases) | Dotfiles and machine setup. Takes a fresh macOS, Arch or Fedora machine to a ready development workstation and keeps several machines in sync. Built on chezmoi and mise. | [Site](https://termage.github.io/athome/) · [Repo](https://github.com/termage/athome) |

## How they fit together

Each tool stands alone. Together they cover the machine, the terminal and the agents inside it.

- **athome** sets up the machine: shell, terminal, editor and tools, the same on macOS, Arch and Fedora.
- **grofe** is the multiplexer: it tracks your agents and restores your sessions itself.
- **canopy** is the setup on top, for grofe or real tmux.

## Get started

```sh
brew install termage/tap/grofe
```

canopy and athome install from a git clone; their sites have the steps:
[canopy](https://termage.github.io/canopy/#install) · [athome](https://termage.github.io/athome/#install)
