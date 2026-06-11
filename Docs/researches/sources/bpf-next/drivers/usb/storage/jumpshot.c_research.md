# Research: sources/bpf-next/drivers/usb/storage/jumpshot.c

Source group: `group-003459-c3cc4b82e2c0`
Grouped report: `Docs/researches/groups/group-003459-c3cc4b82e2c0_research.md`

## `sources/bpf-next/drivers/usb/storage/jumpshot.c`
- Purpose: transport driver for the Lexar Jumpshot CompactFlash reader, speaking a small ATA-like control/bulk protocol and faking enough SCSI behavior for block I/O.
- Important symbols/config: `jumpshot_info` caches sector count, sector size, and sense triplet; `jumpshot_read_data()` / `jumpshot_write_data()` chunk transfers through a bounce buffer capped at 64 KiB; `jumpshot_handle_mode_sense()` synthesizes a few mode pages and sense failures for unsupported page requests.
- Dependencies/integration: overrides `us->transport` in `jumpshot_probe()`, uses usb-storage buffer walkers (`usb_stor_access_xfer_buf`) and generic inquiry filling, and lazily allocates `us->extra` on first command.
- Risks/study notes: `jumpshot_write_data()` initializes `waitcount` but never increments it, so a bad-status polling loop can spin indefinitely; READ CAPACITY depends on raw IDENTIFY reply bytes rather than structured ATA helpers; inquiry and mode-sense responses are mostly synthetic, so behavior is compatibility-driven rather than standards-complete.
