# Research: sources/bpf-next/arch/arm64/include/asm/pgtable-hwdef.h

Source group: `group-000728-3f88e9b1bc09`
Grouped report: `Docs/researches/groups/group-000728-3f88e9b1bc09_research.md`

## `sources/bpf-next/arch/arm64/include/asm/pgtable-hwdef.h`
- Purpose: raw hardware page-table geometry and descriptor-bit definitions for arm64.
- Key symbols/config: `PTDESC_TABLE_SHIFT`, `ARM64_HW_PGTABLE_LEVELS()`, `ARM64_HW_PGTABLE_LEVEL_SHIFT()`, all `{PMD,PUD,P4D,PGDIR}_SHIFT/SIZE/MASK`, contiguous mapping sizes, descriptor bitfields for all levels, PTE attribute encodings, and TCR/TTBR masks.
- Integration/risk/study: depends on `memory.h`; this is foundational arithmetic and bit layout used by most MM/KVM code, and mistakes here would propagate everywhere.
