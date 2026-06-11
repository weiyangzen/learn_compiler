# Research: sources/bpf-next/arch/arm/mm/kasan_init.c

Source group: `group-000714-c1fee8538a48`
Grouped report: `Docs/researches/groups/group-000714-c1fee8538a48_research.md`

## `sources/bpf-next/arch/arm/mm/kasan_init.c`
Purpose: ARM KASAN shadow-memory bootstrap, starting from early scratch-page mappings and transitioning to full shadow population for lowmem and selected vmalloc/module regions. Important symbols/config: temporary tables `tmp_pgd_table` and `tmp_pmd_table`, shadow alloc helpers `kasan_alloc_block*_()`, page-table populators `kasan_pgd_populate()`/`kasan_pmd_populate()`/`kasan_pte_populate()`, `kasan_early_init()`, `kasan_init()`, and special handling for `CONFIG_KASAN_VMALLOC` and ARM LPAE. Integration/risk/study notes: it temporarily switches page tables so instrumented code can run while rebuilding shadow mappings; the sequencing and shadow coverage boundaries are the key study areas, especially the explicit exclusions for highmem and the reuse of `kasan_early_shadow_pte`.
