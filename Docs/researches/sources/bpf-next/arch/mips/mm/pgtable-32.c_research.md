# Research: sources/bpf-next/arch/mips/mm/pgtable-32.c

Source group: `group-000794-8bf78340021e`
Grouped report: `Docs/researches/groups/group-000794-8bf78340021e_research.md`

## `sources/bpf-next/arch/mips/mm/pgtable-32.c`
- Purpose: 32-bit MIPS page table bootstrap. Initializes PGD slots to point at invalid tables and wires fixed mappings plus highmem pkmap state during early MM init.
- Important symbols/config: `pgd_init()` fills `USER_PTRS_PER_PGD` entries with `invalid_pte_table`; `pagetable_init()` initializes `swapper_pg_dir`, calls `fixrange_init()`, and under `CONFIG_HIGHMEM` sets `pkmap_page_table` from the PKMAP virtual range. `set_pmd_at()` is a trivial store only when `CONFIG_TRANSPARENT_HUGEPAGE`.
- Dependencies/integration: relies on global boot page-table objects such as `swapper_pg_dir`, `invalid_pte_table`, `pkmap_page_table`, and MIPS address helpers from `fixmap.h`/`pgalloc.h`.
- Risks/study notes: assumes 32-bit folded page-table layout and correct `USER_PTRS_PER_PGD` split. Highmem path is easy to overlook because it also establishes the permanent kmap PTE base.
