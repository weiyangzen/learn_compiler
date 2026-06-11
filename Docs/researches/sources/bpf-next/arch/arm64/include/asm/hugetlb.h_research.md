# Research: sources/bpf-next/arch/arm64/include/asm/hugetlb.h

Source group: `group-000727-8a5d3c44d6c5`
Grouped report: `Docs/researches/groups/group-000727-8a5d3c44d6c5_research.md`

## `sources/bpf-next/arch/arm64/include/asm/hugetlb.h`
Purpose: arm64 hugetlb hooks for cache/MTE flag clearing, huge PTE operations, and TLB flushing. Key symbols: `arch_clear_hugetlb_flags()`, `arch_make_huge_pte()`, `set_huge_pte_at()`, `huge_ptep_*`, `flush_hugetlb_tlb_range()`. Depends on cacheflush, MTE, page-table geometry, and generic hugetlb code; integrates with hugepage mapping/migration/protection changes. Risks/study: TLB flush stride chooses TTL hints based on mapping size, so page-size geometry matters.
