# Research: sources/bpf-next/arch/arm/mach-versatile/hotplug.c

Source group: `group-000712-e45e75d07c43`
Grouped report: `Docs/researches/groups/group-000712-e45e75d07c43_research.md`

## `sources/bpf-next/arch/arm/mach-versatile/hotplug.c`
- Purpose: imitation hotplug support for development boards lacking real CPU power control.
- Important symbols: `versatile_immitation_enter_lowpower()`, `versatile_immitation_do_lowpower()`, `versatile_immitation_leave_lowpower()`, `versatile_immitation_cpu_die()`.
- Dependencies/integration: used by RealView/VExpress hotplug callbacks with different ACTLR masks.
- Risks/study notes: comments clearly warn this is fake hotplug; CPUs only spin in WFI and rely on release-variable checks, so it should not be copied to real hardware.
