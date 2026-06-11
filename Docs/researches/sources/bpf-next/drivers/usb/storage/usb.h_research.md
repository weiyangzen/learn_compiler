# Research: sources/bpf-next/drivers/usb/storage/usb.h

Source group: `group-003460-e914d0c39e46`
Grouped report: `Docs/researches/groups/group-003460-e914d0c39e46_research.md`

## `sources/bpf-next/drivers/usb/storage/usb.h`
- Purpose: core internal header defining `struct us_data`, unusual-device metadata, dynamic flags, callback types, and shared usb-storage APIs/macros.
- Important symbols: `struct us_unusual_dev`, `struct us_data`, `US_FLIDX_*` dynamic bit indices, `US_IOBUF_SIZE`, `US_SENSE_SIZE`, `module_usb_stor_driver`.
- Dependencies: USB, usb_usual, block, completion, mutex, workqueue, and SCSI host headers.
- Integration role: shared contract across usb-storage core, transports, protocols, and initializers; all major files manipulate `struct us_data`.
- Risks: `struct us_data` layout is effectively an internal ABI within the subsystem; fields like `fflags`, `dflags`, pipe caches, `current_urb`, `iobuf`, and sync primitives are assumed by many files.
- Study notes: `module_usb_stor_driver()` wraps host-template initialization plus USB driver registration, so subdrivers can share the core infrastructure.
