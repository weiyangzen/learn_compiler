# Research: sources/bpf-next/arch/arm/mach-hisi/Makefile

Source group: `group-000698-d21abe143720`
Grouped report: `Docs/researches/groups/group-000698-d21abe143720_research.md`

## `sources/bpf-next/arch/arm/mach-hisi/Makefile`
- Purpose: build map for HiSilicon machine support.
- Important symbols/config: always `hisilicon.o`; adds `platmcpm.o` with `CONFIG_MCPM`, and `platsmp.o`/`hotplug.o` with `CONFIG_SMP`; `platmcpm.o` forces `-march=armv7-a`.
- Dependencies/integration/risk: build composition reflects split between HIP04 MCPM and other SMP-capable families.
