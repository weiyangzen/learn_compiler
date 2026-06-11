# Research: sources/bpf-next/arch/x86/mm/kasan_init_64.c

Source group: `group-000949-c05c2368a0db`
Grouped report: `Docs/researches/groups/group-000949-c05c2368a0db_research.md`

## `sources/bpf-next/arch/x86/mm/kasan_init_64.c`
- Purpose: early 64-bit KASAN shadow setup, including early shared shadow tables, transition to fully populated shadow mappings, and special handling for vmalloc and CPU entry area.
- Important symbols/config: `early_alloc()`, recursive `kasan_populate_pgd/p4d/pud/pmd()`, `kasan_early_init()`, `kasan_init()`, `clear_pgds()`, and shallow population helpers for `CONFIG_KASAN_VMALLOC`. It opportunistically uses huge PUD/PMD mappings when CPU features allow.
- Dependencies/integration/risks/study notes: depends on memblock, early page tables (`early_top_pgt`, `init_top_pgt`), E820-derived `pfn_mapped[]`, NUMA node lookup for shadow allocation locality, and generic KASAN init. Risk areas are 4-level/5-level overlap at `KASAN_SHADOW_END`, preserving unrelated mappings in the last PGD, and ensuring early shadow becomes RO after the switch. Study the comments in `kasan_init()` closely; they explain the address-space collision strategy.
