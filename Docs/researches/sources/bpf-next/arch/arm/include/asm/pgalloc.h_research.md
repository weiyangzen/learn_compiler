# Research: sources/bpf-next/arch/arm/include/asm/pgalloc.h

Source group: `group-000693-c8ce0745b543`
Grouped report: `Docs/researches/groups/group-000693-c8ce0745b543_research.md`

## `sources/bpf-next/arch/arm/include/asm/pgalloc.h`
Purpose: ARM page-table allocation and PMD/PTE population helpers. Key symbols/config: `_PAGE_USER_TABLE`, `_PAGE_KERNEL_TABLE`, `PGD_SIZE`, `pud_populate()`, `pgd_alloc/free()`, PTE cleaning via `clean_pte_table()`, `pte_alloc_one[_kernel]()`, `__pmd_populate()`, `pmd_populate[_kernel]()`. Dependencies/integration: depends on `pgtable-hwdef`, cache/TLB flushing, and generic pgalloc helpers. Risks/study notes: classic 2-level ARM uses split Linux/hardware PTE tables and duplicated PMD entries; forgetting `clean_pte_table()` or `flush_pmd_entry()` would break HW page-walk visibility.
