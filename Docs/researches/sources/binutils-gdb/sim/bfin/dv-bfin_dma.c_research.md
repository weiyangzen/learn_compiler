# Research: sources/binutils-gdb/sim/bfin/dv-bfin_dma.c

Source group: `group-000595-f25bb8eb84f5`
Grouped report: `Docs/researches/groups/group-000595-f25bb8eb84f5_research.md`

## `sources/binutils-gdb/sim/bfin/dv-bfin_dma.c`
Purpose: DMA channel peripheral model. It implements DMA MMRs, descriptor processing, channel execution scheduling, peer-device data movement, IRQ status updates, and DMA read/write callbacks for peripheral peers.

Important symbols/configuration: `struct bfin_dma` with MMR-ordered layout, enable/running helpers, `bfin_dma_process_desc`, `bfin_dma_finish_x`, `bfin_dma_reschedule`, `bfin_dma_hw_event_callback`, MMR callbacks, and DMA callbacks `bfin_dma_dma_read_buffer` / `bfin_dma_dma_write_buffer`.

Dependencies: device helpers, DMAC peer lookup (`dv-bfin_dmac.h`), simulator memory APIs (`sim_read`/`sim_write`), HW DMA callbacks, and config bit definitions in `dv-bfin_dma.h`.

Integration role: acts both as an MMR-backed DMA controller and as an active bus participant. When enabled, it schedules chunked transfers and coordinates with a mapped peripheral peer using `dma_master`/`acked` state from the shared `dv_bfin` prefix.

Risks: implementation is intentionally partial. It only supports simple striding (`abs(x_modify) == ele_size`), comments flag poor handling of partial transfers/stalls, descriptor flow assumptions, and reliance on the producer being master for MDMA. There is a suspicious `addr % dma->base` calculation for MMR offset where most devices use subtraction; worth auditing carefully.

Study notes: follow `CONFIG` write handling, then `bfin_dma_process_desc`, then the event callback. Understanding `DMAFLOW_*`, `NDSIZE`, and the peer/master model is essential.
