# Research: sources/bpf-next/drivers/staging/greybus/power_supply.c

Source group: `group-003317-2b69b7349fe6`
Grouped report: `Docs/researches/groups/group-003317-2b69b7349fe6_research.md`

## `sources/bpf-next/drivers/staging/greybus/power_supply.c`
- Purpose: maps Greybus power-supply protocol instances to Linux `power_supply` devices, with cached property polling and event-driven refresh.
- Important symbols: `struct gb_power_supplies` owns the connection and supply array; `struct gb_power_supply` tracks one supply’s description, dynamic property descriptors, poll work, cache timing, PM state, and registration; `get_psp_from_gb_prop()` maps Greybus property IDs to Linux power-supply enums.
- Configuration/protocol details: cache lifetime is controlled by module-global `cache_time`; periodic refresh backs off exponentially between `update_interval_init` and `update_interval_max`; string properties are fetched once from description and appended separately to `props_raw`.
- Dependencies/integration: Greybus power-supply protocol, Linux power-supply core, delayed work, runtime PM.
- Risks: property-map maintenance is brittle because it mirrors a large enum surface manually; unsupported properties are silently dropped with a warning; `get_property()` ignores the return value of `gb_power_supply_status_get()` and then returns cached data path status, so stale/failing updates may be masked; charging-state PM pinning in `gb_power_supply_state_change()` adds extra lifetime complexity.
- Study notes: this driver is split cleanly into discovery (`description_get`, `prop_descriptors_get`), cached reads, writable-property updates, and event/poll refresh. The property mapping table is the core artifact to audit.
