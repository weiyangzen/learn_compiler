# Research: sources/bpf-next/arch/openrisc/include/asm/pgtable.h

Source group: `group-000799-3d49ea12aab2`
Grouped report: `Docs/researches/groups/group-000799-3d49ea12aab2_research.md`

## `sources/bpf-next/arch/openrisc/include/asm/pgtable.h`
Purpose: main OpenRISC page-table and protection definition header. Key content includes two-level/folded page-table geometry, `VMALLOC_*`, PTE bit layout (`_PAGE_*`), standard page protections, `pte_*`/`pmd_*` helpers, physical-page conversions, swap encoding, and `update_mmu_cache_range()` stub calling `update_cache()`. Integration role: the central VM ABI for OpenRISC; risks: `_PAGE_PRESENT` reuses hardware CC bit in software, and several comments note software-vs-hardware encoding subtleties.
