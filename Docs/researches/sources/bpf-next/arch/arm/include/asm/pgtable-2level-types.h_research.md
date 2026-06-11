# Research: sources/bpf-next/arch/arm/include/asm/pgtable-2level-types.h

Source group: `group-000693-c8ce0745b543`
Grouped report: `Docs/researches/groups/group-000693-c8ce0745b543_research.md`

## `sources/bpf-next/arch/arm/include/asm/pgtable-2level-types.h`
Purpose: C types for classic 2-level page tables. Key symbols/config: `pteval_t`/`pmdval_t` as `u32`, optional strict type-check wrappers, `pgd_t` as two-entry array, value/extractor macros. Dependencies/integration: used by non-LPAE `page.h`/`pgtable.h`. Risks/study notes: `pgd_t` array-of-two reflects the folded Linux-vs-hardware representation and is easy to mishandle if treated like a scalar.
