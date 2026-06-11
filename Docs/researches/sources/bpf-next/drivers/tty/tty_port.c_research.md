# Research: sources/bpf-next/drivers/tty/tty_port.c

Source group: `group-003392-35a0c1a9993b`
Grouped report: `Docs/researches/groups/group-003392-35a0c1a9993b_research.md`

## `sources/bpf-next/drivers/tty/tty_port.c`
- Generic driver-facing `tty_port` helpers for receive/wakeup callbacks, device registration, open/close/hangup/shutdown, carrier handling, and xmit buffer management.
- Important symbols: `tty_port_default_client_ops`, `tty_port_init()/destroy()/put()`, `tty_port_register_device*()`, `tty_port_open()`, `tty_port_block_til_ready()`, `tty_port_close*()`, `tty_port_hangup()`, `tty_port_tty_get()/set()`. It is the main reusable layer real tty drivers build on.
- Risks/study notes: state spans `port->lock`, `port->mutex`, `buf_mutex`, and the tty lock. The open path may drop and reacquire the tty lock while waiting, and `port->count` versus `tty->count` mismatches are explicitly guarded because they are a common failure mode.
