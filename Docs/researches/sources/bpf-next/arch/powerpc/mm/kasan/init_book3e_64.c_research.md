# Research: sources/bpf-next/arch/powerpc/mm/kasan/init_book3e_64.c

Source group: `group-000836-17f78338ea06`
Grouped report: `Docs/researches/groups/group-000836-17f78338ea06_research.md`

## `sources/bpf-next/arch/powerpc/mm/kasan/init_book3e_64.c`
- Purpose: 64-bit Book3E KASAN bootstrap using copied-on-demand page-table levels from the shared early shadow tables.
- Important symbols/config: `kasan_map_kernel_page()`, `kasan_init_phys_region()`, `kasan_early_init()`, `kasan_init()`, plus helpers detecting early shadow PUD/PMD/PTE tables.
- Dependencies/integration: driven by `memblock_alloc_or_panic()`, direct `init_mm` page-table writes, and optional vmalloc zero-shadow removal.
- Risks: table-copy logic assumes untouched shared early KASAN tables can be recognized by physical page identity; if other code mutates them unexpectedly, shadow expansion breaks.
- Study notes: unlike Book3S64 radix, this path explicitly clones intermediate page-table levels as real mappings are installed.
