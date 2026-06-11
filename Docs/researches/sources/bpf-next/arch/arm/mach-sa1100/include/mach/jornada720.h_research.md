# Research: sources/bpf-next/arch/arm/mach-sa1100/include/mach/jornada720.h

Source group: `group-000711-375ec5f79373`
Grouped report: `Docs/researches/groups/group-000711-375ec5f79373_research.md`

## `sources/bpf-next/arch/arm/mach-sa1100/include/mach/jornada720.h`
Tiny board interface for Jornada 7xx SSP/MCU protocol: command byte constants plus exported SSP helpers. It is consumed by `jornada720_ssp.c` and higher-level board drivers; risk is that protocol meanings are entirely hardware-specific and no validation layer exists here.
