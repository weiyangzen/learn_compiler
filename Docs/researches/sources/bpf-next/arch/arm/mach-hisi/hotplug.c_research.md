# Research: sources/bpf-next/arch/arm/mach-hisi/hotplug.c

Source group: `group-000698-d21abe143720`
Grouped report: `Docs/researches/groups/group-000698-d21abe143720_research.md`

## `sources/bpf-next/arch/arm/mach-hisi/hotplug.c`
- Purpose: HiSilicon CPU power on/off and hotplug implementation across Hi3620, HIX5HD2, and HIP01.
- Important symbols: family-specific `*_set_cpu()` functions, `hi3xxx_hotplug_init()`, `cpu_enter_lowpower()`, `hi3xxx_cpu_die()/kill()`, `hix5hd2_cpu_die()`.
- Dependencies/integration/risk: relies on DT-mapped sysctrl blocks and exact register bit layouts; mixed-family reuse of a single `ctrl_base` and state variable is subtle and worth scrutiny.
