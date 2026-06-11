# Research: sources/bpf-next/arch/nios2/include/asm/cacheflush.h

Source group: `group-000798-49ddcce52682`
Grouped report: `Docs/researches/groups/group-000798-49ddcce52682_research.md`

## `sources/bpf-next/arch/nios2/include/asm/cacheflush.h`
- Purpose/integration: Nios II cache/TLB flush API declarations and helper macros.
- Key symbols/deps: declares flush routines for whole cache, mm/range/page, dcache/icache page helpers, vmap/vunmap hooks, user-page copy helpers, dcache-range invalidate/flush, and XArray-based mmap locking wrappers.
- Study notes: `PG_dcache_clean` reuses `PG_arch_1`, so page cleanliness is an arch-specific bit.
