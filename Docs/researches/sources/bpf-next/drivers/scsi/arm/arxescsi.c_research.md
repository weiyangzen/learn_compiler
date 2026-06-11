# Research: sources/bpf-next/drivers/scsi/arm/arxescsi.c

Source group: `group-003179-769820a73791`
Grouped report: `Docs/researches/groups/group-003179-769820a73791_research.md`

## `sources/bpf-next/drivers/scsi/arm/arxescsi.c`
- Purpose: Acorn expansion-card SCSI host driver for ARXE 16-bit hardware, built as a thin board-specific wrapper around the generic `fas216` core.
- Important symbols/config: `struct arxescsi_info` embeds `FAS216_Info`; fixed register offsets (`DMADATA_OFFSET`, `DMASTAT_OFFSET`); `arxescsi_dma_setup()` always selects `fasdma_pseudo`; `arxescsi_pseudo_dma_write()` is ARM inline assembly optimized for 256-byte write bursts; host template uses `fas216_noqueue_command`, `can_queue = 0`, `this_id = 7`.
- Dependencies/integration: depends on Acorn ecard APIs, MMIO accessors, and `fas216_*` lifecycle/error-handling hooks; probe fills `info.ifcfg` and DMA callbacks, then calls `fas216_init()` and `fas216_add()`.
- Risks/study notes: `probe()` never calls `ecard_set_drvdata(ec, host)` but `remove()` expects it, so detach path looks broken; pseudo-DMA logic busy-waits on DRQ/INT and is highly hardware-timing-specific; inline asm has strong ARM/ABI assumptions; this file inherits `fas216_remove()`/`scsi_host_put()` ownership questions from the core API.
