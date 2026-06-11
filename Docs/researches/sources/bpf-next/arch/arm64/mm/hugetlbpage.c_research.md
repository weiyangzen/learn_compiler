# Research: sources/bpf-next/arch/arm64/mm/hugetlbpage.c

Source group: `group-000743-32f37d6acb95`
Grouped report: `Docs/researches/groups/group-000743-32f37d6acb95_research.md`

## `sources/bpf-next/arch/arm64/mm/hugetlbpage.c`
- Purpose: arm64 HugeTLB backend for huge PTE allocation, lookup, install, access-flag updates, and protection changes across `PUD`, `PMD`, `CONT_PMD`, and `CONT_PTE` mappings. The file encodes the supported hugepage matrix and registers hstates in `hugetlbpage_init()`.
- Important symbols/config: `__hugetlb_valid_size()`, `arch_make_huge_pte()`, `huge_pte_alloc()`, `huge_pte_offset()`, `set_huge_pte_at()`, `huge_ptep_set_access_flags()`, and the BBM helpers `get_clear_contig*()` / `clear_flush()`. `CONFIG_CMA` drives gigantic-page CMA sizing, `CONFIG_ARCH_ENABLE_HUGEPAGE_MIGRATION` gates migration support, and erratum `ARM64_WORKAROUND_2645198` changes prot-modify behavior.
- Dependencies/integration: tightly coupled to generic hugetlb code, arm64 page-table helpers (`__set_ptes_anysz`, `pud_mkhuge`, `pmd_mkcont`, `pte_mkcont`), and TLB flush paths. It is the architecture hook layer the generic hugetlb core calls for mapping lifecycle and permission transitions.
- Risks/study notes: contiguous entries require break-before-make on valid-to-valid updates, so correctness depends on clearing and flushing whole contiguous sets, not individual entries. `find_num_contig()` infers whether the `pte_t *` actually aliases PMD storage, which is subtle and worth tracing with page-table layout macros.
