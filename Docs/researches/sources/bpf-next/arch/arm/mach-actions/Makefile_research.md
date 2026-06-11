# Research: sources/bpf-next/arch/arm/mach-actions/Makefile

Source group: `group-000696-1236501a94fe`
Grouped report: `Docs/researches/groups/group-000696-1236501a94fe_research.md`

## `sources/bpf-next/arch/arm/mach-actions/Makefile`
Builds `platsmp.o` only when `CONFIG_SMP` is enabled. This reflects that the visible platform code in this subset is purely SMP bring-up logic.
