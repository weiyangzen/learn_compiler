# Research: sources/bpf-next/drivers/tty/pty.c

Source group: `group-003376-275a30622ffc`
Grouped report: `Docs/researches/groups/group-003376-275a30622ffc_research.md`

## `sources/bpf-next/drivers/tty/pty.c`
- **Purpose:** Core pseudo-terminal implementation for both legacy BSD PTYs and Unix98 `/dev/ptmx`/`devpts` PTYs. It creates master/slave pairs, mediates data flow via tty flip buffers, and handles PTY-specific ioctls and packet mode.
- **Important symbols/config:** `CONFIG_LEGACY_PTYS`, `CONFIG_UNIX98_PTYS`; global drivers `ptm_driver`/`pts_driver`; `devpts_mutex`; core ops like `pty_open()`, `pty_close()`, `pty_write()`, `pty_set_pktmode()`, `ptmx_open()`, `pty_common_install()`.
- **Dependencies:** TTY core (`tty_driver`, `tty_port`, flip buffers, line discipline callbacks), `devpts` APIs (`devpts_new_index`, `devpts_pty_new`, `devpts_kill_index`), poll/wakeup paths, signal delivery (`kill_pgrp`, `tty_vhangup`), and compat ioctl handling.
- **Integration role:** Acts as the PTY backend registered at boot via `device_initcall(pty_init)`. Legacy drivers expose fixed major/minor nodes; Unix98 registers `ptm`/`pts` tty drivers plus the `/dev/ptmx` char device and corresponding `tty_operations`.
- **Risks:** Many state transitions depend on paired `tty->link` validity and flag discipline (`TTY_IO_ERROR`, `TTY_OTHER_CLOSED`, `TTY_PTY_LOCK`). Packet mode uses locking/memory barriers and is easy to break. `ptmx_open()` error unwinding relies on tty/devpts lifetime rules being exact.
- **Study notes:** Follow the pair lifecycle in order: `ptmx_open()`/`pty_common_install()` -> `pty_open()` -> data path (`pty_write`, `pty_unthrottle`) -> control path (`set_termios`, `resize`, ioctls) -> teardown (`pty_close`, `pty_unix98_remove`, `pty_cleanup`).
