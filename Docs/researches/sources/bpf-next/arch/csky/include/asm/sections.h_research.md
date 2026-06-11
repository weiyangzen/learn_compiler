# Research: sources/bpf-next/arch/csky/include/asm/sections.h

Source group: `group-000745-e2a23f0cd4d4`
Grouped report: `Docs/researches/groups/group-000745-e2a23f0cd4d4_research.md`

## `sources/bpf-next/arch/csky/include/asm/sections.h`
Adds C-SKY-specific section/startup symbol declarations on top of generic sections. `_start`, `csky_start`, and `csky_start_secondary` connect linker output to boot assembly. Integration is boot flow across `head.S`, `setup.c`, and SMP bring-up.
