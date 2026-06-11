# Research: sources/bpf-next/arch/openrisc/kernel/dma.c

Source group: `group-000800-815a9778de89`
Grouped report: `Docs/researches/groups/group-000800-815a9778de89_research.md`

## `sources/bpf-next/arch/openrisc/kernel/dma.c`
- Purpose: cache/TLB attribute management for uncached DMA mappings and explicit sync.
- Important symbols: `arch_dma_set_uncached`, `arch_dma_clear_uncached`, `arch_sync_dma_for_device`, PTE walkers toggling `_PAGE_CI`.
- Dependencies/integration: uses page-table walking, local cache flush/invalidate, and kernel TLB flush.
- Risks/study notes: `page_set_nocache()` flushes D-cache via `__pa(addr)`/`__pa(next)` on virtual walker addresses, so correctness depends on direct mapping assumptions; bidirectional DMA intentionally leaves sync to callers.
