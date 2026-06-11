# Research: sources/bpf-next/arch/arm/mach-shmobile/setup-r8a7779.c

Source group: `group-000711-375ec5f79373`
Grouped report: `Docs/researches/groups/group-000711-375ec5f79373_research.md`

## `sources/bpf-next/arch/arm/mach-shmobile/setup-r8a7779.c`
R8A7779 DT machine descriptor selecting `r8a7779_smp_ops` and programming INTCS2 routing/unmask registers. The important integration point is pairing this setup file with `smp-r8a7779.c`; risk is again SoC-specific fixed register values.
