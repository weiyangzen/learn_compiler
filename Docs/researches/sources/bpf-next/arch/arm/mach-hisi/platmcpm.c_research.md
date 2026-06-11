# Research: sources/bpf-next/arch/arm/mach-hisi/platmcpm.c

Source group: `group-000698-d21abe143720`
Grouped report: `Docs/researches/groups/group-000698-d21abe143720_research.md`

## `sources/bpf-next/arch/arm/mach-hisi/platmcpm.c`
- Purpose: HIP04 MCPM-based SMP/hotplug support for quad-cluster Cortex-A15 systems, including reset sequencing and snoop-filter control.
- Important symbols: `hip04_cpu_table`, `hip04_set_snoop_filter()`, `hip04_boot_secondary()`, `hip04_cpu_die()/kill()`, `hip04_smp_init()`, `hip04_boot_method`.
- Dependencies/integration/risk: depends on DT bootwrapper metadata, memblock reservation, sysctrl/fabric mappings, and literal relocation contents for secondary startup; this is highly firmware-sensitive low-level code.
