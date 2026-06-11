# Research: sources/bpf-next/drivers/usb/misc/adutux.c

Source group: `group-003442-040caffcd925`
Grouped report: `Docs/researches/groups/group-003442-040caffcd925_research.md`

## `sources/bpf-next/drivers/usb/misc/adutux.c`
Purpose: character-device USB driver for Ontrak ADU devices, using interrupt endpoints for bidirectional command/data exchange.

Important symbols/configuration:
- `struct adu_device` holds USB interface/device pointers, open/disconnect state, dual read buffers, interrupt URBs, endpoint descriptors, waitqueues, and locks.
- Device matching is fixed to several ADU product IDs under vendor `0x0a07`.
- Character interface is exported through `usb_class_driver adu_class` and `file_operations` (`open/read/write/release`).
- Locking model is explicitly documented:
  - `buflock` spinlock for IRQ/shared-buffer state
  - global `adutux_mutex` for `open_count`
  - per-device `mtx` for sleeping operations

Dependencies/integration:
- Uses USB interface drivers plus class minors from USB core.
- Read/write are interrupt-URB driven rather than bulk/control.

Risks:
- Buffering is hand-rolled: primary/secondary swap logic, waitqueue timing, and URB-finished flags are easy places for races.
- Disconnect/open lifetime is manual and depends on `open_count` plus deferred delete.
- Reads and writes are synchronous from userspace perspective, but backed by interrupt URBs and timeouts.

Study notes:
- Read path centers on swapping filled primary data into the secondary buffer visible to userspace.
- Write path serializes one interrupt-out URB at a time and waits for completion before queuing more.
