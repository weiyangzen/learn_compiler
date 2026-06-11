# Research: sources/bpf-next/drivers/tty/serdev/serdev-ttyport.c

Source group: `group-003376-275a30622ffc`
Grouped report: `Docs/researches/groups/group-003376-275a30622ffc_research.md`

## `sources/bpf-next/drivers/tty/serdev/serdev-ttyport.c`
- **Purpose:** Bridges a `tty_port` into a `serdev_controller`, allowing ordinary tty drivers to expose serial-attached devices through the serdev bus.
- **Important symbols/config:** `struct serport`, `client_ops` (`ttyport_receive_buf`, `ttyport_write_wakeup`), `ctrl_ops` (`ttyport_open`, `ttyport_write_buf`, baud/parity/flow-control ops), `serdev_tty_port_register()/unregister()`.
- **Dependencies:** serdev core, tty port client callbacks, tty open/close/termios operations, modem-control and break callbacks when supported by the tty backend.
- **Integration role:** Adapts controller-side serdev operations onto an underlying tty instance opened by `tty_init_dev()`. It also feeds received tty data back into `serdev_controller_receive_buf()`.
- **Risks:** Assumes the tty driver provides functional `open`/`close`/`write`; unsupported modem or break hooks return `-EOPNOTSUPP`. Active-state tracking via `SERPORT_ACTIVE` gates both RX and TX paths.
- **Study notes:** `ttyport_open()` forces a known raw UART-like termios configuration before marking the link active; this is the main policy layer in the adapter.
