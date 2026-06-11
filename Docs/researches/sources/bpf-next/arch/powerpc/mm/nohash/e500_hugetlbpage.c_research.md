# Research: sources/bpf-next/arch/powerpc/mm/nohash/e500_hugetlbpage.c

Source group: `group-000837-0ea76ff4b244`
Grouped report: `Docs/researches/groups/group-000837-0ea76ff4b244_research.md`

## `sources/bpf-next/arch/powerpc/mm/nohash/e500_hugetlbpage.c`
Adds hugepage TLB preload support for Book3E/e500. `book3e_hugetlb_preload()` converts a hugetlb PTE plus VMA page size into MAS0-3/7 state and installs a TLB1 entry on page fault completion; `__update_mmu_cache()` calls it only for hugetlb VMAs, and `flush_hugetlb_page()` invalidates by hugepage tsize.

Dependencies are CPU-/PACA-specific TLB slot rotation (`tlb1_next()`), optional SMT locking (`book3e_tlb_lock()`/`unlock()`), MAS SPRs, and generic hugetlb helpers such as `hstate_file()` and `huge_page_shift()`. Integration-wise this is the `CONFIG_HUGETLB_PAGE` companion for the e500 nohash backend. Main risks are lockless/stale-TLB races if the per-core lock discipline is wrong and the reliance on round-robin TLB1 replacement without more global eviction policy.
