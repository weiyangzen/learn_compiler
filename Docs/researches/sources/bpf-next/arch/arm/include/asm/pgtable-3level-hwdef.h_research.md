# Research: sources/bpf-next/arch/arm/include/asm/pgtable-3level-hwdef.h

Source group: `group-000693-c8ce0745b543`
Grouped report: `Docs/researches/groups/group-000693-c8ce0745b543_research.md`

## `sources/bpf-next/arch/arm/include/asm/pgtable-3level-hwdef.h`
Purpose: hardware bit definitions for ARM LPAE 3-level page tables. Key symbols/config: table/section bits for PUD/PMD/PTE, shareability/cacheability/AP/XN bits, 40-bit `PHYS_MASK`, TTBR1 split sizing, and TTBCR register fields. Dependencies/integration: used by LPAE pgtable code and PAN/uaccess logic. Risks/study notes: this header encodes both page-table format and TTBCR split policy; `TTBR1_OFFSET/SIZE` is especially important for how user/kernel tables share the address space.
