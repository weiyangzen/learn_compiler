# Research: sources/bpf-next/arch/arm/mach-versatile/platsmp-vexpress.c

Source group: `group-000712-e45e75d07c43`
Grouped report: `Docs/researches/groups/group-000712-e45e75d07c43_research.md`

## `sources/bpf-next/arch/arm/mach-versatile/platsmp-vexpress.c`
- Purpose: Versatile Express SMP setup, including optional MCPM takeover for multi-cluster systems.
- Important symbols: `vexpress_smp_init_ops()` checks every CPU node for an available `cci-control-port` and switches to MCPM if all exist; `vexpress_smp_dt_prepare_cpus()` enables SCU and writes `versatile_secondary_startup` to system flags; `vexpress_smp_dt_ops` optionally uses imitation hotplug.
- Dependencies/integration: depends on `CONFIG_MCPM`, CCI DT phandles, `vexpress_flags_set()`, and shared versatile SMP helpers.
- Risks/study notes: one missing/unavailable CCI control port forces fallback to simpler SMP ops.
