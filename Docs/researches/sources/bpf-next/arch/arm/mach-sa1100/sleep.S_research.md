# Research: sources/bpf-next/arch/arm/mach-sa1100/sleep.S

Source group: `group-000711-375ec5f79373`
Grouped report: `Docs/researches/groups/group-000711-375ec5f79373_research.md`

## `sources/bpf-next/arch/arm/mach-sa1100/sleep.S`
Low-level SA1110 suspend assembly sequence: lowers clocking, applies SDRAM controller workaround, manipulates `MDREFR`/`MDCNFG`/`MSC*`, then sets `PMCR_SF` and spins waiting for sleep. It depends heavily on macros from `hardware.h`/`SA-1100.h`; risks are extreme hardware/revision specificity and cacheline locality requirements explicitly documented in comments.
