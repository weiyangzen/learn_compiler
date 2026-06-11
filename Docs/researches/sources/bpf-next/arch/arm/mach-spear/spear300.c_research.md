# Research: sources/bpf-next/arch/arm/mach-spear/spear300.c

Source group: `group-000711-375ec5f79373`
Grouped report: `Docs/researches/groups/group-000711-375ec5f79373_research.md`

## `sources/bpf-next/arch/arm/mach-spear/spear300.c`
SPEAr300 machine file defining a large PL080 slave-channel mux table, auxdata for PL022/PL080, DT population, and common timer/restart hooks. Integration role is mostly DMA routing metadata; study the `muxval` split between default peripherals and `ras*` channels.
