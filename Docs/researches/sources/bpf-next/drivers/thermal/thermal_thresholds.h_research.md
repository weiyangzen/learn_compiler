# Research: sources/bpf-next/drivers/thermal/thermal_thresholds.h

Source group: `group-003367-327d3fb67327`
Grouped report: `Docs/researches/groups/group-003367-327d3fb67327_research.md`

## `sources/bpf-next/drivers/thermal/thermal_thresholds.h`
- Purpose: header for user-threshold support.
- Important symbols: `struct user_threshold` and all threshold lifecycle/query functions.
- Dependencies: list_head and thermal core consumers.
- Integration role: exposes the threshold subsystem to `thermal_core.c` and `thermal_netlink.c`.
- Risks: none beyond ordinary list/lifetime discipline; actual semantics live in the `.c`.
- Study notes: small but important because it defines the extra per-zone list that sits alongside real trips.
