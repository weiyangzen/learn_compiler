# Research: sources/bpf-next/arch/x86/include/asm/pgtable_32.h

Source group: `group-000916-5f472260890a`
Grouped report: `Docs/researches/groups/group-000916-5f472260890a_research.md`

## `sources/bpf-next/arch/x86/include/asm/pgtable_32.h`
32-bit frontend that selects `pgtable-2level.h` or `pgtable-3level.h`, declares initial page-table symbols, `paging_init()`, `sync_initial_page_table()`, `kpte_clear_flush()`, and boot sizing macros like `PAGE_TABLE_SIZE()`/`LOWMEM_PAGES`. Integration role: binds the generic x86 pgtable layer to concrete 32-bit boot structures. Study note: Linux models i386 as “folded 3-level” even when hardware is 2-level.
