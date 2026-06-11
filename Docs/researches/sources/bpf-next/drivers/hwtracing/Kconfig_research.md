# Research: sources/bpf-next/drivers/hwtracing/Kconfig

Source group: `group-001900-f9823a0e8e74`
Grouped report: `Docs/researches/groups/group-001900-f9823a0e8e74_research.md`

## `sources/bpf-next/drivers/hwtracing/Kconfig`
Small umbrella menu for hardware tracing support. It does not define symbols directly beyond the menu; instead it sources `stm`, `intel_th`, and `ptt` Kconfig trees. Integration role is organizational, not behavioral. Study note: CoreSight has its own nested Kconfig elsewhere and is not sourced from this specific file snippet.
