# Research: sources/bpf-next/arch/arm/mach-at91/Makefile

Source group: `group-000696-1236501a94fe`
Grouped report: `Docs/researches/groups/group-000696-1236501a94fe_research.md`

## `sources/bpf-next/arch/arm/mach-at91/Makefile`
Build map for AT91 family objects, selecting SoC-family files plus PM support objects under `CONFIG_ATMEL_PM`. It also generates `pm_data-offsets.h` from assembler output and wires it as a dependency of `pm_suspend.o`; this is notable binary-build plumbing.
