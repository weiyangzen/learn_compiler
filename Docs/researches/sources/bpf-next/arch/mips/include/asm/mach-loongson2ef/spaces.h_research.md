# Research: sources/bpf-next/arch/mips/include/asm/mach-loongson2ef/spaces.h

Source group: `group-000774-3d843a233b4d`
Grouped report: `Docs/researches/groups/group-000774-3d843a233b4d_research.md`

## `sources/bpf-next/arch/mips/include/asm/mach-loongson2ef/spaces.h`
Purpose: Loongson2EF cached-segment override for 64-bit builds. It sets `CAC_BASE` then includes generic spaces. Risks/study: otherwise inherits the generic memory model.
