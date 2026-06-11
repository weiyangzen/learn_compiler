# Research: sources/bpf-next/drivers/usb/serial/cyberjack.c

Source group: `group-003450-a7de1009c709`
Grouped report: `Docs/researches/groups/group-003450-a7de1009c709_research.md`

## `sources/bpf-next/drivers/usb/serial/cyberjack.c`
- Purpose: usb-serial driver for the REINER SCT cyberJack reader, using interrupt notifications to schedule bulk reads and a staged frame-assembly transmit path.
- Important symbols: `struct cyberjack_private` tracks pending read bytes (`rdtodo`) and a multi-frame write buffer (`wrbuf`, `wrfilled`, `wrsent`); `cyberjack_read_int_callback()` interprets 4-byte interrupt announcements and kicks bulk-in URBs; `cyberjack_write()` accumulates a full protocol frame before submitting the first bulk-out URB; `cyberjack_write_bulk_callback()` continues sending remaining frame segments.
- Dependencies: usb-serial core, interrupt and bulk URBs, TTY flip buffer APIs, device-specific 3-byte length framing.
- Integration role: specialized reader driver that uses usb-serial mostly as a tty conduit while implementing its own framing and transfer scheduling.
- Risks: write path silently drops/reset buffers on overflow or submit failure; `write_room()` is a placeholder; interrupt protocol assumptions are hard-coded (`actual_length == 4 && data[0] == 0x01`).
- Study notes: unlike generic usb-serial drivers, this one does not use `usb_serial_generic_open()` and manages read/write URB choreography directly.
