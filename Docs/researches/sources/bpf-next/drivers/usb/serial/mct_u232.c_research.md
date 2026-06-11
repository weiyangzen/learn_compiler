# Research: sources/bpf-next/drivers/usb/serial/mct_u232.c

Source group: `group-003454-671adc104bed`
Grouped report: `Docs/researches/groups/group-003454-671adc104bed_research.md`

## `sources/bpf-next/drivers/usb/serial/mct_u232.c`

- Purpose: usb-serial driver for MCT USB-RS232 adapters and compatible rebadges, combining vendor control requests with one bulk/interrupt data path and a second interrupt endpoint for modem/error events.
- Important symbols/configuration: `struct mct_u232_private` caches a redirected `read_urb`, modem/line-control state, last MSR/LSR, and throttle flags. Device table includes MCT, Sitecom, D-Link hub, and Belkin rebadge IDs. `mct_u232_calculate_baud_rate()` has device-specific divisor/code logic depending on product ID.
- Data path/integration: `mct_u232_port_probe()` repurposes `serial->port[1]->interrupt_in_urb` as the actual read URB for port 0, meaning the driver expects a second interrupt-in endpoint. `mct_u232_read_int_callback()` handles both exceptional 2-byte status packets and “usual bulk-in pipe” data delivered through the same callback when `transfer_buffer_length > 2`.
- Control/configuration path: baud is programmed by `mct_u232_set_baud_rate()`, which also sends two undocumented follow-up vendor requests to mimic the Windows driver, including CTS gating. `mct_u232_set_line_ctrl()` sets parity/data bits/stop bits/break. `mct_u232_set_modem_ctrl()` controls DTR/RTS.
- TTY behavior: supports break, DTR/RTS, `tiocmget/set`, `tiocmiwait`, and hardware-flow-control-aware throttle/unthrottle by dropping/restoring RTS. `set_termios()` also handles B0 by dropping DTR/RTS.
- Dependencies: constants and request encodings come from `mct_u232.h`; usb-serial core provides generic icount helpers and wait support. ABI-sensitive behavior depends on exact endpoint topology and vendor request codes.
- Risks: one callback multiplexes both data and status based on URB length, which is brittle. Some vendor requests are explicitly “unknown” and justified only by Windows-driver behavior. Error reporting from LSR is not fully implemented. The port-probe assumption about `serial->port[1]` is non-obvious and device-layout-specific.
- Study notes: this file is a good example of reverse-engineered protocol emulation, especially where undocumented follow-up requests are sent purely for compatibility.
