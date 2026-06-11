# Research: sources/bpf-next/arch/arm/mach-versatile/platsmp-realview.c

Source group: `group-000712-e45e75d07c43`
Grouped report: `Docs/researches/groups/group-000712-e45e75d07c43_research.md`

## `sources/bpf-next/arch/arm/mach-versatile/platsmp-realview.c`
- Purpose: RealView-specific SMP preparation layered on the shared Versatile holding-pen model.
- Important symbols: `realview_smp_prepare_cpus()` maps/enables SCU, marks CPUs possible, and writes `versatile_secondary_startup` into a syscon flags register; `realview_dt_smp_ops` optionally uses imitation hotplug.
- Dependencies/integration: registered via `CPU_METHOD_OF_DECLARE(..., "arm,realview-smp", ...)`; depends on both SCU and syscon DT nodes.
- Risks/study notes: comments mention a fallback `"arm,arm11mp-scu"` compatible for bad older DTs, showing DT compatibility baggage.
