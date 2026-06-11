# Research: sources/bpf-next/drivers/thermal/thermal_helpers.c

Source group: `group-003367-327d3fb67327`
Grouped report: `Docs/researches/groups/group-003367-327d3fb67327_research.md`

## `sources/bpf-next/drivers/thermal/thermal_helpers.c`
- Purpose: shared helper functions around zone temperature reads, cdev state updates, trend detection, and slope/offset accessors.
- Important symbols: `get_tz_trend()`, `thermal_trip_is_bound_to_cdev()`, `__thermal_zone_get_temp()`, `thermal_zone_get_temp()`, `__thermal_cdev_update()`, `thermal_cdev_update()`, `thermal_zone_get_slope()`, `thermal_zone_get_offset()`.
- Dependencies: thermal core internals, tracepoints, notification/debug helpers reached indirectly through cdev updates.
- Integration role: centralizes common behaviors used by the core and other files: emulated temperature override, “deepest target wins” cooling-device state resolution, and simple trend fallback when drivers do not implement `get_trend`.
- Risks: emulation is deliberately blocked above critical temperature; callers must respect locking contracts (`__thermal_zone_get_temp()` requires `tz->lock`, `__thermal_cdev_update()` expects cdev locking).
- Study notes: separating `__...` locked helpers from public wrappers is a recurring pattern in this subsystem.
