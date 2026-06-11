# Research: sources/bpf-next/arch/riscv/include/asm/pgalloc.h

Source group: `group-000857-0bc2a9e097b5`
Grouped report: `Docs/researches/groups/group-000857-0bc2a9e097b5_research.md`

## `sources/bpf-next/arch/riscv/include/asm/pgalloc.h`
RISC-V MMU page-table allocation/population helpers. Key symbols are `pmd_populate*`, `pud_populate`, `p4d_populate*`, `pgd_populate*`, `pgd_alloc`, and TLB teardown helpers like `__pte_free_tlb`; they translate virtual table addresses to PFNs and encode `_PAGE_TABLE`. Depends on generic pgalloc, MM types, and TLB gather APIs; integrates with multi-level page-table setup while honoring runtime `pgtable_l4_enabled`/`pgtable_l5_enabled`. Risk/study point: the runtime folding checks mean 64-bit configurations can behave as 3-, 4-, or 5-level tables, so free/populate helpers are intentionally conditional.
