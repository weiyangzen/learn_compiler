# Research: sources/bpf-next/drivers/usb/serial/xr_serial.c

Source group: `group-003458-1917c346f7ea`
Grouped report: `Docs/researches/groups/group-003458-1917c346f7ea_research.md`

## `sources/bpf-next/drivers/usb/serial/xr_serial.c`
- Purpose: multi-device USB-to-serial driver for several MaxLinear/Exar families with different vendor register maps and capabilities.
- Important symbols: `struct xr_type` abstracts per-chip register width, USB recipient, register addresses, optional hooks, and feature bits; `xr_types[]` defines four hardware families; `struct xr_data` stores selected type, channel, and RS-485 config.
- Core mechanics: `xr_set_reg()`/`xr_get_reg()` issue vendor control transfers using chip-specific encoding; line setup is split between XR21V141X custom register programming (`xr21v141x_set_line_settings()`, fractional baud masks) and CDC `SET_LINE_CODING` for other families.
- Integration role: `xr_probe()` claims the CDC data interface and stores type info; `xr_port_probe()` enables “custom driver” mode when needed, initializes GPIO direction/mode, and derives the channel number from interface numbering.
- User-facing features: modem control via active-low GPIO bits, break control, hardware/software flow control, DTR/RTS management, and `TIOCGRS485`/`TIOCSRS485` with sanitization of supported flags.
- Dependencies: usb-serial core, CDC descriptor parsing, USB class requests, `serial_rs485`, termios helpers, and family-specific GPIO/UART register semantics.
- Risks: some helper calls intentionally ignore failures (`xr_set_flow_mode()` writes several registers without checking every return); `xr_tiocmset_port()` overwrites `ret` on the second register write; unsupported CS5/CS6 modes are silently rewritten to prior/default width.
- Study notes: this file is a good example of a table-driven driver: most family differences are captured in `xr_type`, while the higher-level tty logic stays shared.
