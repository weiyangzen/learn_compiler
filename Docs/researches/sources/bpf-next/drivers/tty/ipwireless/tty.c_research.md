# Research: sources/bpf-next/drivers/tty/ipwireless/tty.c

Source group: `group-003374-441932b2f89c`
Grouped report: `Docs/researches/groups/group-003374-441932b2f89c_research.md`

## `sources/bpf-next/drivers/tty/ipwireless/tty.c`
- Purpose: TTY frontend for IPWireless channels. It registers `ttyIPWp*` devices, bridges open/close/write/ioctl semantics to hardware and PPP, and forwards inbound data into the tty flip buffer.
- Important symbols/configuration: three tty types (`TTYTYPE_MODEM`, `TTYTYPE_MONITOR`, `TTYTYPE_RAS_RAW`), minor layout constants, global `ttys[]`, and per-port `struct ipw_tty` with `tty_port`, channel mapping, control-line shadow state, mutex, and queued TX byte count.
- Dependencies: Linux tty core (`tty_port`, `tty_driver`, flip buffer helpers, `tty_vhangup`, `tty_hangup`), PPP ioctl numbers, internal network/hardware APIs, and module param `ipwireless_loopback`.
- Integration role: `ipwireless_tty_create()` allocates a trio of devices per free slot range and associates them with network channels. Opening a modem tty triggers `ipwireless_ppp_open()`, closing the last modem user triggers `ipwireless_ppp_close()`. `ipwireless_tty_notify_control_line_change()` propagates DCD loss into a hangup so userspace PPP can detect link drop.
- Risks: several comments explicitly call out locking uncertainty around ioctl/hangup/write-room paths. `ipw_write()` always sends on `IPW_CHANNEL_RAS` rather than `tty->channel_idx`, which is deliberate for the exposed raw/modem model but easy to misread. Partial creation failure in `ipwireless_tty_create()` can leak already-added TTYs unless callers clean up via the higher-level object destroy path.
- Study notes: understand the minor-number scheme first: each base slot yields modem, monitor, and optionally raw-RAS devices separated by `IPWIRELESS_PCMCIA_MINOR_RANGE`.
