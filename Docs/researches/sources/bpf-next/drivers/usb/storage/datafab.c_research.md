# Research: sources/bpf-next/drivers/usb/storage/datafab.c

Source group: `group-003458-1917c346f7ea`
Grouped report: `Docs/researches/groups/group-003458-1917c346f7ea_research.md`

## `sources/bpf-next/drivers/usb/storage/datafab.c`
- Purpose: vendor transport for Datafab USB-to-ATA CompactFlash readers, translating a small SCSI subset into ATA-like bulk commands.
- Important symbols: `struct datafab_info` stores detected sector count/size and selected LUN; `datafab_determine_lun()` probes dual-slot devices by issuing IDENTIFY DEVICE to candidate LUNs; `datafab_transport()` handles `INQUIRY`, `READ/WRITE_{10,12}`, `READ_CAPACITY`, `TEST_UNIT_READY`, `REQUEST_SENSE`, `MODE_SENSE_{6,10}`, `START_STOP`, and medium removal.
- Core mechanics: `datafab_read_data()` and `_write_data()` chunk transfers to at most 64 KiB, build 8-byte ATA-ish command blocks into `us->iobuf`, and shuttle payload through bounce buffers plus `usb_stor_access_xfer_buf()`.
- Dependencies: usb-storage bulk helpers, SCSI command decoding, unusual-device tables from `unusual_datafab.h`.
- Integration role: registered as `us->transport` in `datafab_probe()`, with bulk-only reset and `max_lun = 1`.
- Risks: SCSI emulation is intentionally “bogus” in places; mode-sense data is hard-coded; media-change detection depends on `START_STOP` behavior observed experimentally; some response checks are minimal, e.g. write completion only validates a two-byte status pair.
- Study notes: unlike `alauda.c`, this driver is mostly a thin ATA command shim with some dual-slot discovery logic, not a full flash mapping layer.
