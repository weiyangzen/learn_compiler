# Research: sources/bpf-next/arch/csky/abiv1/inc/abi/pgtable-bits.h

Source group: `group-000744-689464a260f7`
Grouped report: `Docs/researches/groups/group-000744-689464a260f7_research.md`

## `sources/bpf-next/arch/csky/abiv1/inc/abi/pgtable-bits.h`
- Purpose: ABI v1 software/hardware PTE bit definitions and swap encoding.
- Key symbols: `_PAGE_*`, `_CACHE_*`, `__swp_type`, `__swp_offset`, `__swp_entry`.
- Dependencies/integration: consumed by page-table code and generic swap helpers.
- Risks: bit reuse (`_PAGE_SWP_EXCLUSIVE` at bit 9) must stay consistent with present/nonpresent semantics.
- Study notes: documents the exact 32-bit swap PTE packing.
