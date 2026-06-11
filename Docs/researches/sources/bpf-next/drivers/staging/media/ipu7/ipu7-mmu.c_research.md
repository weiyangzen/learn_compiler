# Research: sources/bpf-next/drivers/staging/media/ipu7/ipu7-mmu.c

Source group: `group-003338-2eb20bddb025`
Grouped report: `Docs/researches/groups/group-003338-2eb20bddb025_research.md`

## `sources/bpf-next/drivers/staging/media/ipu7/ipu7-mmu.c`
- Purpose: software-managed two-level IPU MMU implementation, including page-table allocation, map/unmap, TLB invalidation, hardware programming, and trash-buffer setup.
- Important symbols: `ipu7_mmu_hw_init()` programs MMU/ZLX hardware and allocates a trash page/range; `ipu7_mmu_map()`/`unmap()` enforce alignment and fill L1/L2 tables; `tlb_invalidate()` writes invalidate registers and polls completion.
- Dependencies: Linux DMA API, IOVA allocator, cache flush helpers, IPU DMA wrapper, hardware variant descriptors, and register macros from `ipu7-mmu.h`.
- Integration role: provides IOVA translation services for child IPU blocks; runtime PM resume paths call `ipu7_mmu_hw_init()` before ISYS starts using DMA.
- Risks: page tables are allocated with raw pages and manually DMA-mapped/unmapped, so lifetime bugs are costly; `l2_unmap()` logs “unmap not mapped” but keeps iterating; cleanup mixes page-table ownership and dummy-page ownership in a way that must exactly mirror allocation order.
- Study notes: the design uses a dummy page and dummy L2 PT so unmapped IOVAs resolve safely; `ready` under `ready_lock` gates invalidation/hardware access during suspend/resume.
