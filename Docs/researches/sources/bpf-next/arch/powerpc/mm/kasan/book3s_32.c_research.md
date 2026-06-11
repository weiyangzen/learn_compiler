# Research: sources/bpf-next/arch/powerpc/mm/kasan/book3s_32.c

Source group: `group-000836-17f78338ea06`
Grouped report: `Docs/researches/groups/group-000836-17f78338ea06_research.md`

## `sources/bpf-next/arch/powerpc/mm/kasan/book3s_32.c`
- Purpose: Book3S-32 KASAN shadow setup, preferring BAT mappings for shadow coverage before falling back to page tables.
- Important symbols/config: `kasan_init_region()`, `bat_block_size()`, `find_free_bat()`, `setbat()`, `update_bats()`.
- Dependencies/integration: sits atop generic `kasan_init_shadow_page_tables()` and `kasan_update_early_region()` from `init_32.c`.
- Risks: partial BAT coverage plus page-table fallback means two mapping mechanisms coexist; free BAT availability directly affects coverage strategy.
- Study notes: this is the 32-bit Book3S specialization of the weak `kasan_init_region()` hook.
