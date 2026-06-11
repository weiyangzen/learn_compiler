# Research: sources/bpf-next/arch/arm64/include/asm/sparsemem.h

Source group: `group-000729-8d3c872ce2cd`
Grouped report: `Docs/researches/groups/group-000729-8d3c872ce2cd_research.md`

## `sources/bpf-next/arch/arm64/include/asm/sparsemem.h`
Purpose: sparsemem sizing policy for arm64. It derives `MAX_PHYSMEM_BITS` from runtime physical-address masking and fixes `SECTION_SIZE_BITS` per base page size to keep vmemmap and hugepage assumptions valid. Risk: comments make clear the section-size values are build constraints, not tunables.
