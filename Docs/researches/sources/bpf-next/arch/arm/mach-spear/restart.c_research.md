# Research: sources/bpf-next/arch/arm/mach-spear/restart.c

Source group: `group-000711-375ec5f79373`
Grouped report: `Docs/researches/groups/group-000711-375ec5f79373_research.md`

## `sources/bpf-next/arch/arm/mach-spear/restart.c`
Platform restart handler: soft restart jumps to ROM with `soft_restart(0)`, while hard reset uses either SPEAr13xx system reset register or SP810 `sysctl_soft_reset()` on older families. It is simple but highly platform-specific reset plumbing.
