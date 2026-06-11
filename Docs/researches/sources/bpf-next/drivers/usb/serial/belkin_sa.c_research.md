# Research: sources/bpf-next/drivers/usb/serial/belkin_sa.c

Source group: `group-003450-a7de1009c709`
Grouped report: `Docs/researches/groups/group-003450-a7de1009c709_research.md`

## `sources/bpf-next/drivers/usb/serial/belkin_sa.c`
- Purpose: USB serial driver for Belkin/Peracom/GoHubs single-port adapters using vendor control requests for line setup and control signals.
- Important symbols: `struct belkin_sa_private` tracks control-state shadowing, last line/modem status, and a `bad_flow_control` quirk keyed from `bcdDevice`; `belkin_sa_set_termios()` translates baud/parity/data bits/stop bits/flow control into `BSA_USB_CMD(...)` requests; interrupt URB updates MSR/LSR shadow state and bulk read applies error flags to input data.
- Dependencies: usb-serial core, device-specific constants from `belkin_sa.h`, TTY/termios helpers, interrupt URB status model.
- Integration role: classic usb-serial device driver with vendor-command configuration and shadowed modem-control state.
- Risks: `tiocmget()` reports shadowed state rather than a fresh device read; many configuration failures are only logged and do not necessarily roll back termios; older firmware gets `bad_flow_control`, masking `BELKIN_SA_FLOW_IRTS`.
- Study notes: the driver treats B0 specially by dropping DTR/RTS and disabling flow control, matching serial semantics.
