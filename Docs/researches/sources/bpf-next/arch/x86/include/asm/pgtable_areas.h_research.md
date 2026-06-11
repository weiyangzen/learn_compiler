# Research: sources/bpf-next/arch/x86/include/asm/pgtable_areas.h

Source group: `group-000916-5f472260890a`
Grouped report: `Docs/researches/groups/group-000916-5f472260890a_research.md`

## `sources/bpf-next/arch/x86/include/asm/pgtable_areas.h`
Thin wrapper exposing `CPU_ENTRY_AREA_*` mappings and size, selecting 32-bit-specific area definitions when needed. Integration role: common higher-level include for code that only needs CPU entry area layout.
