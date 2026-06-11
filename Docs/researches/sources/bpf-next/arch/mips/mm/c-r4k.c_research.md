# Research: sources/bpf-next/arch/mips/mm/c-r4k.c

Source group: `group-000793-f5796ae65e7e`
Grouped report: `Docs/researches/groups/group-000793-f5796ae65e7e_research.md`

## `sources/bpf-next/arch/mips/mm/c-r4k.c`
- Purpose: main cache backend for R4K-class and many later MIPS CPUs, including SMP behavior, cache probing, DMA cache maintenance, and errata handling.
- Important symbols: `r4k_on_each_cpu()`, `r4k_op_needs_ipi()`, `probe_pcache()`, `setup_scache()`, `r4k_flush_cache_*`, `r4k_dma_cache_*`, `r4k_cache_init()`.
- Dependencies/integration: depends on many CPU feature flags, blast helpers, CM presence, kmap helpers, and TLB/MMU context functions. Installs virtually every arch cache operation used elsewhere.
- Risks: highly feature-conditional and errata-heavy; behavior changes materially by CPU type. Many fast paths depend on aliasing, inclusive-cache, or icache-fill-from-dcache assumptions. Wrong feature detection would cause stale instruction/data visibility bugs.
- Study notes: this is the core cache implementation to understand for modern MIPS builds in this subset.
