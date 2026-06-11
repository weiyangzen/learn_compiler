# Research: sources/bpf-next/drivers/scsi/arm/oak.c

Source group: `group-003179-769820a73791`
Grouped report: `Docs/researches/groups/group-003179-769820a73791_research.md`

## `sources/bpf-next/drivers/scsi/arm/oak.c`
- Purpose: Oak NCR5380-based SCSI driver, again using the macro-inclusion pattern to specialize the generic NCR5380 core for Oak MMIO layout.
- Important symbols/config: register access is direct shifted MMIO; `oakscsi_pread()` implements a polling receive path using `STAT` and `DATA`; host template is non-IRQ (`host->irq = NO_IRQ`), `can_queue = 16`, `cmd_per_lun = 2`, `max_sectors = 128`.
- Dependencies/integration: probe ioremaps MEMC space, initializes NCR5380 with late DMA setup flags, and registers with the SCSI midlayer; runtime behavior mostly comes from included `../NCR5380.c`.
- Risks/study notes: `oakscsi_pwrite()` is effectively a stub with debug `printk()`s and an infinite polling loop, so write support appears unusable from the visible code; `probe()` never stores driver data on the ecard but `remove()` expects it; the file is best read as hardware glue, not as the main protocol implementation.
