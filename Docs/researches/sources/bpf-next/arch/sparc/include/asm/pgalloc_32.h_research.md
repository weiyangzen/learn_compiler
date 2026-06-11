# Research: sources/bpf-next/arch/sparc/include/asm/pgalloc_32.h

Source group: `group-000886-4b1278906400`
Grouped report: `Docs/researches/groups/group-000886-4b1278906400_research.md`

## `sources/bpf-next/arch/sparc/include/asm/pgalloc_32.h`
Purpose: sparc32 SRMMU page-table allocator API. It exposes nocache-backed alloc/free helpers (`srmmu_get_nocache`, `srmmu_free_nocache`), fast PGD/PMD/PTE allocation wrappers, and population helpers that encode SRMMU PTDs via `__nocache_pa()` and `set_pte()`. Dependencies are `pgtsrmmu.h`, `vaddrs.h`, `page.h`, and external MM functions; integration is with the SRMMU page-table format that stores table pages in a nocache pool. Risk: allocator correctness depends on special uncached virtual/physical translations, so misuse outside SRMMU assumptions would break MMU coherence.
