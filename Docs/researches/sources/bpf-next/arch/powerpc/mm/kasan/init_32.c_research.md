# Research: sources/bpf-next/arch/powerpc/mm/kasan/init_32.c

Source group: `group-000836-17f78338ea06`
Grouped report: `Docs/researches/groups/group-000836-17f78338ea06_research.md`

## `sources/bpf-next/arch/powerpc/mm/kasan/init_32.c`
- Purpose: core 32-bit KASAN early shadow bootstrap, page-table allocation, region remapping, and late vmalloc shadow cleanup.
- Important symbols/config: `kasan_init_shadow_page_tables()`, weak `kasan_init_region()`, `kasan_update_early_region()`, `kasan_mmu_init()`, `kasan_init()`, `kasan_late_init()`, `kasan_early_init()`.
- Dependencies/integration: uses `memblock`, early shadow page/PTE arrays, arch MMU feature checks, and total-lowmem iteration.
- Risks: early shadow gets remapped from writable bootstrap mappings to RO zero-page mappings; order matters. `kasan_early_shadow_pte` sharing assumptions are central to later replacement.
- Study notes: this file provides the common scaffold for the 32-bit per-platform region allocators.
