# Research: sources/bpf-next/arch/csky/abiv2/inc/abi/pgtable-bits.h

Source group: `group-000744-689464a260f7`
Grouped report: `Docs/researches/groups/group-000744-689464a260f7_research.md`

## `sources/bpf-next/arch/csky/abiv2/inc/abi/pgtable-bits.h`
- Purpose: ABI v2 PTE bit definitions and swap encoding.
- Key symbols: `_PAGE_*`, `_CACHE_*`, `__swp_type`, `__swp_offset`, `__swp_entry`.
- Dependencies/integration: page-table and swap core.
- Risks: bit layout differs materially from v1; swap offset is split across bit 8 and bits 10-31.
- Study notes: another important v1/v2 divergence point.
