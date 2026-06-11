# Research: sources/bpf-next/arch/arm/include/asm/pgtable-hwdef.h

Source group: `group-000693-c8ce0745b543`
Grouped report: `Docs/researches/groups/group-000693-c8ce0745b543_research.md`

## `sources/bpf-next/arch/arm/include/asm/pgtable-hwdef.h`
Purpose: config switch between LPAE and classic hardware page-table bit headers. Key symbols/config: includes either `pgtable-3level-hwdef.h` or `pgtable-2level-hwdef.h`. Dependencies/integration: umbrella include for ARM page-table code. Risks/study notes: no logic beyond build-time selection.
