# Research: sources/bpf-next/arch/loongarch/mm/hugetlbpage.c

Source group: `group-000751-960c5461c459`
Grouped report: `Docs/researches/groups/group-000751-960c5461c459_research.md`

## `sources/bpf-next/arch/loongarch/mm/hugetlbpage.c`
- Purpose: huge-page page-table allocation/lookup helpers and PMD-to-TLB-entry conversion.
- Important symbols: `huge_pte_alloc()`, `huge_pte_offset()`, and `pmd_to_entrylo()`.
- Dependencies/integration: bridges generic hugeTLB code to LoongArch page-table layout and TLB entry format, especially `_PAGE_HUGE` and `_PAGE_HGLOBAL`.
- Risks: `pmd_to_entrylo()` panics if called on a non-leaf PMD; huge-page encoding depends on bit transformations between PMD format and hardware `ENTRYLO`.
- Study notes: pairs directly with huge-page refill/update logic in `tlb.c` and `tlbex.S`.
