# Research: sources/bpf-next/arch/sparc/mm/hugetlbpage.c

Source group: `group-000895-46624281c99c`
Grouped report: `Docs/researches/groups/group-000895-46624281c99c_research.md`

## `sources/bpf-next/arch/sparc/mm/hugetlbpage.c`
SPARC64 hugepage TTE encoding/decoding and hugepte manipulation. It translates hugepage shifts to sun4u/sun4v TTE size bits, constructs huge PTEs in `arch_make_huge_pte()`, allocates/locates hugepte storage at `pud`/`pmd`/`pte` levels, and expands or clears multi-entry huge mappings in `__set_huge_pte_at()` and `huge_ptep_get_and_clear()` while updating `mm->context.hugetlb_pte_count`.

Dependencies are TLB type, page-table layout, and optional ADI (`VM_SPARC_ADI`). Risks are architecture-specific size encoding, fabricated multi-entry mappings for some sizes, and the need to batch TLB invalidation correctly for both `HPAGE_SIZE` and `REAL_HPAGE_SIZE`.
