# Research: sources/bpf-next/arch/sh/kernel/dma-coherent.c

Source group: `group-000882-d935b204e709`
Grouped report: `Docs/researches/groups/group-000882-d935b204e709_research.md`

## `sources/bpf-next/arch/sh/kernel/dma-coherent.c`
- Purpose: arch DMA cache-maintenance helpers: `arch_dma_prep_coherent()` purges a newly coherent buffer, and `arch_sync_dma_for_device()` selects invalidate/writeback/purge based on `dma_data_direction`.
- Integration: wraps SH cache ops via `sh_cacheop_vaddr()` and region flush helpers. Risk/study: default case is `BUG()`, so bad direction values are fatal.
