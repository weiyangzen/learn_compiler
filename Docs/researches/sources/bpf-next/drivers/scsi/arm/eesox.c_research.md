# Research: sources/bpf-next/drivers/scsi/arm/eesox.c

Source group: `group-003179-769820a73791`
Grouped report: `Docs/researches/groups/group-003179-769820a73791_research.md`

## `sources/bpf-next/drivers/scsi/arm/eesox.c`
- Purpose: EESOX “Fast” SCSI host driver around `fas216`, adding EESOX-specific FIFO pseudo-DMA, optional real DMA, IRQ gating, and runtime terminator control.
- Important symbols/config: control/status space is split across `EESOX_DMASTAT`, `EESOX_CONTROL`, and `EESOX_DMADATA`; `eesoxscsi_buffer_in()`/`eesoxscsi_buffer_out()` transfer via FIFO occupancy (`REG_CFIS`) and MMIO `readl`/`writel`; both proc-style `write_info` and sysfs `bus_term` interfaces toggle termination; DMA capability adds `CNTL3_BS8`.
- Dependencies/integration: ties into `fas216_intr`, `fas216_queue_command`, `copy_SCp_to_sg()`, Linux DMA mapping, and Acorn expansion-card IRQ registration; probe creates the sysfs attribute before `fas216_init()`, then requests IRQ/DMA and registers the host.
- Risks/study notes: `device_create_file()` return value is ignored; `dma_map_sg()` has no visible unmap; pseudo-DMA code uses `(u32)buf` for alignment, which is explicitly 32-bit-centric; remove path has the same likely double-`scsi_host_put()` issue after `fas216_remove()`.
