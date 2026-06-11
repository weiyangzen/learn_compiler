# Research: sources/bpf-next/drivers/thermal/thermal_thresholds.c

Source group: `group-003367-327d3fb67327`
Grouped report: `Docs/researches/groups/group-003367-327d3fb67327_research.md`

## `sources/bpf-next/drivers/thermal/thermal_thresholds.c`
- Purpose: implementation of user-defined per-zone thresholds independent of firmware-defined trips.
- Important symbols: `struct user_threshold` list handling, `thermal_thresholds_init/exit()`, `thermal_thresholds_handle()`, `thermal_thresholds_add/delete/flush()`, `thermal_threshold_find_boundaries()`.
- Dependencies: thermal core locking and notification hooks, list sorting.
- Integration role: each zone holds a sorted `user_thresholds` list; on temperature updates the core asks this file both for boundary hints (`low/high`) and for notification generation when thresholds are crossed up or down.
- Risks: thresholds participate in trip programming decisions through `low/high`, so user actions can influence interrupt windows and polling behavior; duplicate-temperature handling merges directions onto one node, which is compact but easy to overlook.
- Study notes: unlike trips, thresholds are notification-oriented and do not directly invoke governors or critical actions.
