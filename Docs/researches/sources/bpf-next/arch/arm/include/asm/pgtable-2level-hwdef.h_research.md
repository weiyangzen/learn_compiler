# Research: sources/bpf-next/arch/arm/include/asm/pgtable-2level-hwdef.h

Source group: `group-000693-c8ce0745b543`
Grouped report: `Docs/researches/groups/group-000693-c8ce0745b543_research.md`

## `sources/bpf-next/arch/arm/include/asm/pgtable-2level-hwdef.h`
Purpose: hardware bit definitions for short-descriptor ARMv4-v7 page tables. Key symbols/config: PMD section/table bits, domain/protection bits, cacheability encodings, PTE type/AP/TEX/shared/ng bits, and `PHYS_MASK`. Dependencies/integration: consumed by classic non-LPAE page-table code. Risks/study notes: several names overload behavior across CPU generations (`APX`, `COHERENT`, TEX meanings), so code using these must know target architecture semantics.
