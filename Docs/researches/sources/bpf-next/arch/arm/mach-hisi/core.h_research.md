# Research: sources/bpf-next/arch/arm/mach-hisi/core.h

Source group: `group-000698-d21abe143720`
Grouped report: `Docs/researches/groups/group-000698-d21abe143720_research.md`

## `sources/bpf-next/arch/arm/mach-hisi/core.h`
- Purpose: shared prototypes for HiSilicon CPU boot/hotplug helpers.
- Important symbols: `hi3xxx_set/get_cpu_jump`, `secondary_startup`, `hi3xxx_cpu_die/kill/set_cpu`, `hix5hd2_set_cpu`, `hip01_set_cpu`.
- Dependencies/integration/risk: declarations expose per-family CPU-power APIs used by SMP and hotplug code.
