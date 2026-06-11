# Research: sources/bpf-next/arch/arm/include/debug/vexpress.S

Source group: `group-000694-97f6ddbad20c`
Grouped report: `Docs/researches/groups/group-000694-97f6ddbad20c_research.md`

## `sources/bpf-next/arch/arm/include/debug/vexpress.S`
Purpose: Versatile Express debug wrapper with optional runtime UART0 map detection. Important symbols/config: original vs RS1 physical offsets, `CONFIG_DEBUG_VEXPRESS_UART0_DETECT`, CPU ID check in `addruart`, and reuse of `<debug/pl01x.S>`. Dependencies/integration: wrapper around PL01x for board-family-specific address selection. Risks/study: CPU-ID-based memory-map guess is heuristic, not a generic bus discovery mechanism.
