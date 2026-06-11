# Research: sources/bpf-next/arch/mips/include/asm/mach-loongson2ef/machine.h

Source group: `group-000774-3d843a233b4d`
Grouped report: `Docs/researches/groups/group-000774-3d843a233b4d_research.md`

## `sources/bpf-next/arch/mips/include/asm/mach-loongson2ef/machine.h`
Purpose: compile-time machine-type selector macros for Loongson2EF builds. It maps selected configs to `LOONGSON_MACHTYPE`, integrating kernel build configuration with machine identification. Risks/study: if multiple configs overlap, the later definition wins.
