# Research: sources/bpf-next/drivers/scsi/arm/cumana_1.c

Source group: `group-003179-769820a73791`
Grouped report: `Docs/researches/groups/group-003179-769820a73791_research.md`

## `sources/bpf-next/drivers/scsi/arm/cumana_1.c`
- Purpose: Cumana SCSI-1/16-bit driver using the generic NCR5380 core via macro-based inclusion of `../NCR5380.h` and `../NCR5380.c`.
- Important symbols/config: register access is routed through `cumanascsi_read()`/`cumanascsi_write()`; pseudo-DMA helpers `cumanascsi_pread()` and `cumanascsi_pwrite()` use board-specific `CTRL`/`STAT` registers and a 32-byte fast path with `L()`/`H()` packing macros; host template enables IRQ-driven queueing with `can_queue = 16`, `cmd_per_lun = 2`, `max_sectors = 128`.
- Dependencies/integration: probe allocates `struct NCR5380_hostdata`, ioremaps separate control and pseudo-DMA windows, initializes the NCR5380 core with `FLAG_DMA_FIXUP | FLAG_LATE_DMA_SETUP`, requests the card IRQ, then registers with the SCSI midlayer.
- Risks/study notes: `probe()` also omits `ecard_set_drvdata(ec, host)` although `remove()` reads it; pseudo-DMA is polling-heavy and depends on exact status-bit semantics; there is no visible DMA unmap concept because this path is board-local pseudo-DMA only; the include-driven core pattern means most runtime behavior lives in the generic NCR5380 sources, not in this file.
