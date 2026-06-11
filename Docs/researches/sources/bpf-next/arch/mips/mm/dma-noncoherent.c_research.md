# Research: sources/bpf-next/arch/mips/mm/dma-noncoherent.c

Source group: `group-000793-f5796ae65e7e`
Grouped report: `Docs/researches/groups/group-000793-f5796ae65e7e_research.md`

## `sources/bpf-next/arch/mips/mm/dma-noncoherent.c`
- Purpose: non-coherent DMA cache maintenance helpers and arch DMA setup.
- Important symbols: `arch_dma_prep_coherent()`, `arch_dma_set_uncached()`, `arch_sync_dma_for_device()`, `arch_sync_dma_for_cpu()`, `arch_setup_dma_ops()`, `cpu_needs_post_dma_flush()`.
- Dependencies/integration: delegates actual cache ops to `dma_cache_wback/_inv/_wback_inv`, which are provided by cache backends.
- Risks: post-DMA CPU invalidation is CPU-specific and conservative; missing a required post-DMA flush would expose stale speculative fills. Highmem pages are handled piecemeal through `kmap_atomic`.
- Study notes: the file distinguishes Linux “coherent” terminology from MIPS hardware coherency explicitly.
