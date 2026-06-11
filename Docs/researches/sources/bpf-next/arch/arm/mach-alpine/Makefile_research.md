# Research: sources/bpf-next/arch/arm/mach-alpine/Makefile

Source group: `group-000696-1236501a94fe`
Grouped report: `Docs/researches/groups/group-000696-1236501a94fe_research.md`

## `sources/bpf-next/arch/arm/mach-alpine/Makefile`
Builds `alpine_machine.o` always and `platsmp.o alpine_cpu_pm.o` only with `CONFIG_SMP`. That split matches machine description versus SMP/power-management support.
