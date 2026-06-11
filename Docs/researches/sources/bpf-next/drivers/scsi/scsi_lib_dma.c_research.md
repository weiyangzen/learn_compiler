# Research: sources/bpf-next/drivers/scsi/scsi_lib_dma.c

Source group: `group-003273-1344a58edbe2`
Grouped report: `Docs/researches/groups/group-003273-1344a58edbe2_research.md`

## `sources/bpf-next/drivers/scsi/scsi_lib_dma.c`
- Purpose: thin DMA-dependent wrappers for mapping and unmapping a command’s S/G lists against the host DMA device.
- Important symbols: `scsi_dma_map()` and `scsi_dma_unmap()`, both exported.
- Dependencies: `cmd->device->host->dma_dev`, `scsi_sg_count()`, `scsi_sglist()`, and the generic DMA API `dma_map_sg()` / `dma_unmap_sg()`.
- Integration role: LLDDs or shared core paths can call these helpers instead of open-coding DMA setup for `struct scsi_cmnd`.
- Risks: assumes the command’s scatterlists were already allocated and populated; returns `-ENOMEM` on mapping failure even though the failure source is DMA mapping, not heap allocation.
- Study notes: this file is intentionally minimal; the interesting setup work happens earlier in `scsi_lib.c` via `scsi_alloc_sgtables()`.
