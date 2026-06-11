# Research: sources/bpf-next/arch/s390/mm/hugetlbpage.c

Source group: `group-000874-26baff038071`
Grouped report: `Docs/researches/groups/group-000874-26baff038071_research.md`

## `sources/bpf-next/arch/s390/mm/hugetlbpage.c`
- Purpose: s390 hugepage entry encoding/decoding and hugepage page-table allocation helpers for PMD-size and PUD-size mappings.
- Important symbols: `__pte_to_rste()` and `__rste_to_pte()` translate between normal PTE semantics and region/segment huge-entry encodings; `__set_huge_pte_at()`, `huge_ptep_get()`, `__huge_ptep_get_and_clear()`, `huge_pte_alloc()`, `huge_pte_offset()`.
- Dependencies/config: tied to s390 DAT entry bit layouts, swap-entry helpers, and hardware features `cpu_has_edat1()` / `cpu_has_edat2()`.
- Integration role: architecture backend for generic hugetlb code, especially where s390 reuses PMD/PUD entries as huge leafs with different hardware encodings.
- Risks: conversion tables are dense and easy to break; present/none/swap distinctions must remain consistent across both directions. Wrong table-type handling would corrupt 2G hugepages.
- Study notes: `arch_hugetlb_valid_size()` is hardware-gated: PMD hugepages need EDAT1, PUD hugepages need EDAT2. `arch_hugetlb_cma_order()` only advertises CMA support for 2G hugepages.
