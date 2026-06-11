# Research: sources/bpf-next/drivers/usb/serial/wishbone-serial.c

Source group: `group-003458-1917c346f7ea`
Grouped report: `Docs/researches/groups/group-003458-1917c346f7ea_research.md`

## `sources/bpf-next/drivers/usb/serial/wishbone-serial.c`
- Purpose: tiny usb-serial driver for a Wishbone-Serial adapter that needs vendor-specific open/close signaling in addition to generic serial I/O.
- Important symbols: `usb_gsi_openclose()` sends vendor control request `0xB0` with `wValue` 1 or 0 to mark stream start/end; `wishbone_serial_open()` and `_close()` wrap generic open/close.
- Dependencies: usb-serial core, USB control messaging, interface-number lookup via `cur_altsetting->desc.bInterfaceNumber`.
- Integration role: ensures the Etherbone/Wishbone side renegotiates bus parameters at stream start and drops cycle state at stream end before/after ordinary bulk serial traffic.
- Risks: only open/close are specialized; there is no extra recovery if the device loses sync mid-stream; close ignores errors from `usb_gsi_openclose(port, 0)`.
- Study notes: the ID table matches a vendor-specific interface triple (`0xFF/0xFF/0xFF`), so binding is intentionally narrow.
