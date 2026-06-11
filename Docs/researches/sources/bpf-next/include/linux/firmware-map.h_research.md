# Research: sources/bpf-next/include/linux/firmware-map.h

Source group: `group-003756-4d8288c50e83`
Grouped report: `Docs/researches/groups/group-003756-4d8288c50e83_research.md`

## `sources/bpf-next/include/linux/firmware-map.h`
- Purpose: optional firmware memory-map registration API.
- Important symbols: `firmware_map_add_early()`, `firmware_map_add_hotplug()`, `firmware_map_remove()`.
- Dependencies/integration: feature exists only with `CONFIG_FIRMWARE_MEMMAP`; otherwise all calls return success stubs.
- Risks/study notes: callers can use it unconditionally, but behavior silently disappears without the config. The API is range- and type-string-based, so consistency of `type` labels matters elsewhere, not here.
