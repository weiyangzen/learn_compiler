# Research: sources/bpf-next/drivers/usb/serial/aircable.c

Source group: `group-003450-a7de1009c709`
Grouped report: `Docs/researches/groups/group-003450-a7de1009c709_research.md`

## `sources/bpf-next/drivers/usb/serial/aircable.c`
- Purpose: USB serial driver for the AIRcable Bluetooth dongle, handling its framed 64-byte HCI-like transport.
- Important symbols: fixed VID/PID table; framing constants (`TX_HEADER_*`, `RX_HEADER_*`, `HCI_COMPLETE_FRAME`); `aircable_prepare_write_buffer()` prepends a 4-byte transmit header and drains `write_fifo`; `aircable_process_read_urb()` treats received data as 64-byte frames and strips headers when present.
- Dependencies: usb-serial core FIFO/write-buffer helpers, TTY flip buffer APIs, USB core IDs.
- Integration role: supplies a mostly generic single-port driver with custom framing rules but generic throttle/unthrottle.
- Risks: receive path decides `has_headers` once from the beginning of the URB and applies that to every 64-byte chunk; malformed or mixed-format URBs may be misparsed. Comments mention undocumented headerless overflow behavior, and the implementation intentionally uses a heuristic.
- Study notes: `calc_num_ports()` ignores the firmware-access interface by refusing interfaces without bulk-out endpoints.
