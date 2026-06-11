# Research: sources/bpf-next/arch/csky/include/asm/memory.h

Source group: `group-000744-689464a260f7`
Grouped report: `Docs/researches/groups/group-000744-689464a260f7_research.md`

## `sources/bpf-next/arch/csky/include/asm/memory.h`
- Purpose: high-level virtual memory layout constants.
- Key symbols: `FIXADDR_TOP`, `PKMAP_BASE`, `VMALLOC_START/END`, optional `FIXADDR_TCM`, `TCM_NR_PAGES`.
- Dependencies/integration: depends on `PAGE_OFFSET`, `LOWMEM_LIMIT`, TCM config.
- Risks: these constants define kernel VA layout boundaries.
- Study notes: pairs with `page.h` for direct-map and PFN translation semantics.
