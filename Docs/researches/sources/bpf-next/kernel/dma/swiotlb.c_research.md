# Research: sources/bpf-next/kernel/dma/swiotlb.c

Source group: `group-003912-97e9e4931747`
Grouped report: `Docs/researches/groups/group-003912-97e9e4931747_research.md`

## `sources/bpf-next/kernel/dma/swiotlb.c`
- Purpose: full software I/O TLB implementation for DMA bounce buffering, including boot/late init, slot allocator, sync/bounce logic, dynamic pool growth, debugfs stats, and restricted DMA pools.
- Important symbols/config: core state `io_tlb_default_mem`, `struct io_tlb_slot`, `struct io_tlb_area`; boot param `swiotlb=` parsed by `setup_io_tlb_npages()`; mapping primitives `swiotlb_tbl_map_single()`, `__swiotlb_tbl_unmap_single()`, `swiotlb_map()`; large feature branches under `CONFIG_SWIOTLB_DYNAMIC`, `CONFIG_DEBUG_FS`, `CONFIG_DMA_RESTRICTED_POOL`.
- Dependencies/integration: ties into device DMA fields (`dev->dma_io_tlb_mem`, `dma_uses_io_tlb`), memory encryption helpers, DMA coherent pools for atomic encrypted allocations, RCU lists for dynamic pools, tracepoints, KMSAN, reserved memory, and generic DMA mask/alignment helpers.
- Risks/study notes: allocator correctness depends on subtle slot accounting, alignment, and segment-boundary rules; bounce path has highmem and partial-write preservation logic; dynamic pool path uses memory barriers/RCU to publish transient pools safely; several failure cases intentionally warn or leak rather than risk re-encryption/freeing corrupted state.
