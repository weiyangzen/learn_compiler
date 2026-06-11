# Research: sources/bpf-next/arch/csky/include/asm/fixmap.h

Source group: `group-000744-689464a260f7`
Grouped report: `Docs/researches/groups/group-000744-689464a260f7_research.md`

## `sources/bpf-next/arch/csky/include/asm/fixmap.h`
- Purpose: fixed-address mapping layout definitions.
- Key symbols: `enum fixed_addresses`, `FIXADDR_SIZE`, `FIXADDR_START`, `FIX_TCM`, `FIX_KMAP_BEGIN/END`, declarations `fixrange_init`, `fixaddr_init`.
- Dependencies/integration: depends on `CONFIG_HIGHMEM` and optional TCM support.
- Risks: enum ordering determines virtual layout.
- Study notes: maps arch-specific fixed areas before including generic fixmap helpers.
