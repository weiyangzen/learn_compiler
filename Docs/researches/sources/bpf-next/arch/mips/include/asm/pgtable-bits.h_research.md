# Research: sources/bpf-next/arch/mips/include/asm/pgtable-bits.h

Source group: `group-000782-28e18359cf15`
Grouped report: `Docs/researches/groups/group-000782-28e18359cf15_research.md`

## `sources/bpf-next/arch/mips/include/asm/pgtable-bits.h`
- Purpose: defines software and hardware PTE bit positions for multiple MIPS MMU variants and cache attribute encodings.
- Key symbols: `enum pgtable_bits` variants for XPA, 36-bit MIPS32, R3K, and R4K-style MMUs; derived flags like `_PAGE_PRESENT`, `_PAGE_NO_EXEC`, `_CACHE_MASK`, `PFN_PTE_SHIFT`, `_PFN_MASK`, `pte_to_entrylo()`, and `_PAGE_CHG_MASK`.
- Dependencies/integration/risk: depends on CPU feature macros like `CONFIG_CPU_HAS_RIXI`, `CONFIG_MIPS_HUGE_TLB_SUPPORT`, and optional special/soft-dirty support; this is central to all PTE construction and TLB programming. Risk is very high: a wrong shift or mask breaks PFN extraction, access permissions, or EntryLo conversion.
