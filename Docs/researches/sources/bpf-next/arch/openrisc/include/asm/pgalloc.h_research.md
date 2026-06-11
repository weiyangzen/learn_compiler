# Research: sources/bpf-next/arch/openrisc/include/asm/pgalloc.h

Source group: `group-000799-3d49ea12aab2`
Grouped report: `Docs/researches/groups/group-000799-3d49ea12aab2_research.md`

## `sources/bpf-next/arch/openrisc/include/asm/pgalloc.h`
Purpose: page-table allocation helpers for OpenRISC. Important pieces are `pmd_populate_kernel()`, `pmd_populate()`, `pgd_alloc()` copying the kernel half from `swapper_pg_dir`, `pte_alloc_one_kernel()` declaration, and `__pte_free_tlb`; it depends on MM and memblock state. Integration role: page-table allocation backend; study note: comment notes current behavior differs from the simpler all-zero PGD style because kernel mappings must already be present.
