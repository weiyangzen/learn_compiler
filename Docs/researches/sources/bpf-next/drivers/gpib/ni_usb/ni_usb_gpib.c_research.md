# Research: sources/bpf-next/drivers/gpib/ni_usb/ni_usb_gpib.c

Source group: `group-001307-5ca02c59bb3f`
Grouped report: `Docs/researches/groups/group-001307-5ca02c59bb3f_research.md`

## `sources/bpf-next/drivers/gpib/ni_usb/ni_usb_gpib.c`
- Purpose: full USB transport driver for NI/MC/KUSB USB-to-GPIB adapters, bridging Linux USB probe/suspend/resume and the `gpib_interface` operations exposed to the GPIB core.
- Key symbols: `ni_usb_priv` state is used everywhere; bulk/control helpers (`ni_usb_send/receive_*`), protocol parsers (`ni_usb_parse_status_block`, `parse_board_ibrd_readback`, `ni_usb_parse_register_read_block`), initialization (`ni_usb_setup_init`, `ni_usb_init`), and hotplug lifecycle (`ni_usb_attach`, `ni_usb_detach`, `ni_usb_driver_*`).
- Protocol/configuration: the file manually builds NI USB command frames, status blocks, register read/write packets, and termination blocks; timeout handling is split between a device-specific timeout code (`ni_usb_timeout_code`) and host-side URB timers (`ni_usb_timeout_msecs`, `bulk_timer`).
- Dependencies and integration: depends on Linux USB core, `gpibP.h` board/event/status machinery, `nec7210`/`tnt4882` register constants, and `ni_usb_gpib.h` packet/ID definitions; the exported integration point is `ni_usb_gpib_interface`, while USB enumeration uses `ni_usb_bus_driver`.
- Concurrency model: global `ni_usb_hotplug_lock` serializes attach/detach/probe/disconnect; per-device mutexes split bulk, control, interrupt, and addressed-transfer paths; interrupt URBs and control polling cooperate to keep `board->status` and wait queues updated.
- Risks/study notes: attach/error paths are cleanup-heavy and visibly leak in some branches (`ni_usb_allocate_private()` succeeds, then `ni_usb_attach()` can return without freeing `board->private_data`); many protocol constants are empirical and documented as reverse-engineered; `ni_usb_serial_poll_status()` is a stub returning `0`; teardown locks some mutexes and frees the object without explicit unlock, so correctness relies on object disposal rather than balanced mutex lifecycle.
