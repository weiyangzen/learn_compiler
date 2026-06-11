# Research: sources/bpf-next/drivers/scsi/3w-xxxx.c

Source group: `group-003166-8967c550fee1`
Grouped report: `Docs/researches/groups/group-003166-8967c550fee1_research.md`

## `sources/bpf-next/drivers/scsi/3w-xxxx.c`
- Purpose: legacy 3ware storage controller driver for older controller families, combining native read/write command submission with local emulation of several SCSI commands (`INQUIRY`, `MODE_SENSE`, `READ_CAPACITY`, `TEST_UNIT_READY`, `REQUEST_SENSE`, `SYNCHRONIZE_CACHE`) and a legacy character-device control path.
- Important symbols/config: `TW_DRIVER_VERSION`, global `tw_device_extension_list[]`, `twe_major`, sysfs `stats`, `driver_template`, and the opcode-dispatch core in `tw_scsi_queue_lck()`. The char device `twe` supports `TW_OP_AEN_LISTEN` and `TW_CMD_PACKET_WITH_DATA`.
- Command path: `tw_state_request_start()/finish()` manage request IDs, `tw_post_command_packet()` submits or pends commands, and `tw_interrupt()` drains response/attention/command interrupts. Read/write commands go through `tw_scsiop_read_write()` with scatter-gather DMA; non-data SCSI commands are often implemented by querying firmware tables and copying synthetic responses into the request buffer.
- Reset/AEN path: `tw_reset_sequence()` issues soft reset, drains AENs (`tw_aen_drain_queue()`), performs `tw_initconnection()`, and tries `tw_setfeature()`. AENs are stored as raw codes in an in-memory circular queue, unlike the richer event structs used by the newer drivers.
- Dependencies: Linux PCI/DMA/SCSI APIs plus many hidden macros/types from the unavailable `3w-xxxx.h` (`TW_Command`, `TW_Param`, opcode values, unit-status tables, AEN strings, sense tables). The file uses `inl/outl` on `pci_resource_start()` rather than `ioremap`-based MMIO helpers.
- Integration role: binds PCI IDs for older 3ware families, exposes legacy management interfaces, and supplies a compatibility layer that makes firmware table lookups look like standard SCSI device behavior.
- Risks: explicit open/remove race in `tw_chrdev_open()`; global char-device unregister happens on every remove even if multiple adapters exist; request-ID/free-queue logic assumes capacity is always available; `tw_setfeature()` has a suspicious error path that touches `tw_dev->srb[request_id]` while operating on an internal request; heavy dependence on hidden header definitions means on-wire layouts and endian assumptions cannot be safely changed from this file alone.
- Study notes: this driver is structurally older than the `9xxx`/`sas` drivers: more SCSI command emulation is done in-driver, AEN handling is code-based rather than structured, and the transport is legacy `inl/outl` queueing instead of the newer packed Apache/Liberator flows.
