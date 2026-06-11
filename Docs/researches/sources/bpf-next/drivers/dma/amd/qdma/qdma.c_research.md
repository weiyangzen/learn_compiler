# Research: sources/bpf-next/drivers/dma/amd/qdma/qdma.c

Source group: `group-001259-088578d97af9`
Grouped report: `Docs/researches/groups/group-001259-088578d97af9_research.md`

## `sources/bpf-next/drivers/dma/amd/qdma/qdma.c`
- Purpose: platform `dmaengine` driver for AMD QDMA in memory-mapped mode, handling indirect context programming, queue/ring setup, descriptor submission, interrupt aggregation, and device registration.
- Important symbols:
  - `qdma_get_field()` / `qdma_set_field()`: generic bitfield extraction/insertion over multiword context/register images.
  - `qdma_prog_context()`: serialized indirect context read/write/clear path via `ctxt_lock`.
  - `qdma_alloc_queues()`, `qdma_alloc_queue_resources()`: per-direction queue objects plus coherent descriptor-ring allocation.
  - `qdma_hw_enqueue()`: converts SG entries into hardware MM descriptors, tracks partial progress in `qdma_mm_vdesc`.
  - `qdma_queue_isr()`: drains interrupt aggregation ring, advances queue completion state, completes `virt-dma` descriptors, and rearms ring CIDX.
  - `amd_qdma_probe()`: resource mapping, identifier check, HW info fetch, queue/IRQ init, `dma_device` registration.
- Dependencies: `regmap` MMIO access, `virt-dma`, platform data from `linux/platform_data/amd_qdma.h`, coherent DMA memory, external register layout tables `qdma_regos_default`/`qdma_regfs_default`.
- Integration role: exposes `DMA_SLAVE | DMA_PRIVATE` channels in both `DMA_MEM_TO_DEV` and `DMA_DEV_TO_MEM`; queue selection is direction-based via `qdma_filter_fn()`.
- Risks:
  - Context writes assume zeroed buffers; `qdma_set_field()` only ORs bits and never clears.
  - Interrupt completion path assumes hardware/software descriptor accounting stays consistent; `qdma_queue_isr()` walks `vchan_next_desc()` without much defensive checking.
  - Error handling is shallow: global errors are logged/acked, but no queue reset or recovery path is visible.
  - IRQ numbering depends on platform resource layout (`queue_irq_start = res->start + 1`, error IRQ is previous vector).
- Study notes: this file is centered on QDMA’s indirect-context model and aggregated interrupt ring semantics; read it alongside the bitfield/struct definitions in `qdma.h`.
