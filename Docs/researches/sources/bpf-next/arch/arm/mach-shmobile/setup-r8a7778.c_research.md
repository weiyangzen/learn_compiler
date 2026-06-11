# Research: sources/bpf-next/arch/arm/mach-shmobile/setup-r8a7778.c

Source group: `group-000711-375ec5f79373`
Grouped report: `Docs/researches/groups/group-000711-375ec5f79373_research.md`

## `sources/bpf-next/arch/arm/mach-shmobile/setup-r8a7778.c`
R8A7778 DT machine descriptor with a custom IRQ init routine that routes all interrupts to ARM and unmasks specific INTCS2 lines. It is straightforward platform bring-up glue; the hardcoded unmask values are the key study target.
