# Research: sources/bpf-next/arch/arm/include/asm/pgtable-3level.h

Source group: `group-000693-c8ce0745b543`
Grouped report: `Docs/researches/groups/group-000693-c8ce0745b543_research.md`

## `sources/bpf-next/arch/arm/include/asm/pgtable-3level.h`
Purpose: Linux-side LPAE page-table geometry, software PTE/PMD bits, and PMD/PTE helpers. Key symbols/config: sizes/shifts, hugetlb constants, `L_PTE_*` and `L_PMD_*` flags, `pte_same()`, `pte_huge()`/`pmd_trans_huge()`, PMD bit-manipulation helpers, `set_pmd_at()`, `pmd_modify()`, and `pmd_mkinvalid()`. Dependencies/integration: used by generic MM on LPAE ARM, with heavy coupling to `cpu_set_pte_ext()` and hardware `PTE_EXT_NG` behavior. Risks/study notes: this file documents a subtle hugetlb comparison fix via masking `PTE_EXT_NG`; PMD writable/dirty semantics are software-emulated and encoded through AP bits.
