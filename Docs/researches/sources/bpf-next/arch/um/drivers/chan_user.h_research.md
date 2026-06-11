# Research: sources/bpf-next/arch/um/drivers/chan_user.h

Source group: `group-000897-8b057a32112a`
Grouped report: `Docs/researches/groups/group-000897-8b057a32112a_research.md`

## `sources/bpf-next/arch/um/drivers/chan_user.h`
Purpose: public host-side channel API.

Important symbols/configuration: `struct chan_opts` carries announce callback, xterm title, and raw-mode preference; `struct chan_ops` defines backend hooks for init/open/read/write/window-size/free/winch. Exports standard backends (`fd_ops`, `null_ops`, `port_ops`, `pts_ops`, `pty_ops`, `tty_ops`, `xterm_ops`) plus generic helper functions and the `__channel_help` macro.

Dependencies/integration: included by channel backends and by `chan.h`/`line.h`.

Risks/study notes: `chan_ops->init` receives the backend-specific suffix after the type key; parsing contracts are backend-owned. `winch` is just a capability flag; actual SIGWINCH wiring happens in higher layers.
