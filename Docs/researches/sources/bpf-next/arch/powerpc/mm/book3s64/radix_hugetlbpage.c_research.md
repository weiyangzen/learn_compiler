# Research: sources/bpf-next/arch/powerpc/mm/book3s64/radix_hugetlbpage.c

Source group: `group-000835-bf73ab2f7aa5`
Grouped report: `Docs/researches/groups/group-000835-bf73ab2f7aa5_research.md`

## `sources/bpf-next/arch/powerpc/mm/book3s64/radix_hugetlbpage.c`
Radix-specific hugetlb flush/protection helpers. `radix__flush_hugetlb_page()`, `radix__local_flush_hugetlb_page()`, and `radix__flush_hugetlb_tlb_range()` derive page size from the VMA’s hstate and call radix TLB/PWC invalidation routines; `radix__huge_ptep_modify_prot_commit()` adds a POWER9 nMMU workaround by flushing before relaxing permissions when coprocessors are active. Integration is intentionally narrow, serving as the radix counterpart to hash hugetlb handlers.
