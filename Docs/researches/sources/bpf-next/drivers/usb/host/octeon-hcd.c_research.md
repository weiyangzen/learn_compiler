# Research: sources/bpf-next/drivers/usb/host/octeon-hcd.c

Source group: `group-003434-1ec109050a06`
Grouped report: `Docs/researches/groups/group-003434-1ec109050a06_research.md`

## `sources/bpf-next/drivers/usb/host/octeon-hcd.c`
- Purpose: full Cavium Octeon USB 2.0 host controller driver, implementing its own transfer scheduler, root-hub emulation, DMA/FIFO handling, split transactions, and Linux `hc_driver`/`platform_driver` glue.
- Important symbols/config: `struct octeon_hcd` is the controller state; `struct cvmx_usb_pipe` and `struct cvmx_usb_transaction` model queued endpoint work; `CVMX_USB_INITIALIZE_FLAGS_*` selects refclock and DMA mode; `MAX_CHANNELS`, `MAX_TRANSFER_BYTES`, and `MAX_TRANSFER_PACKETS` encode hardware limits; `USB_SET_FIELD32` is the core CSR read-modify-write helper.
- Dependencies: Linux USB HCD core (`usb_hcd`, URBs, root-hub callbacks), Octeon CSR/MMIO helpers from `<asm/octeon/octeon.h>`, and register/bitfield definitions from `octeon-hcd.h`; device-tree properties drive clock type/rate and compatible matching.
- Integration role: `octeon_hc_driver` wires controller lifecycle (`start/stop`), URB queueing/dequeueing, frame reads, DMA map/unmap, and hub operations; `octeon_usb_probe()` initializes clocks/PHY/reset sequencing, model-specific errata workarounds, DMA mask, IRQ, and HCD registration.
- Risks: the transfer state machine is complex, especially split transactions and no-DMA fallback; isochronous bookkeeping repurposes `urb->setup_packet` as private storage; several paths depend on exact CSR semantics and Octeon model errata; scheduling and completion logic are lock-sensitive and tightly coupled to `actual_bytes`, PID toggles, and frame timing.
- Study notes: read this in the order `probe -> cvmx_usb_initialize -> open/submit -> schedule/start_channel -> poll_channel -> complete`; the control-transfer stage machine and split-transaction handling are the densest logic; root-hub support is minimal and single-port.
