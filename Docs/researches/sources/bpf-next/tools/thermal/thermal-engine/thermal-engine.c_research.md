# Research: sources/bpf-next/tools/thermal/thermal-engine/thermal-engine.c

Source group: `group-004677-ee7247c8818d`
Grouped report: `Docs/researches/groups/group-004677-ee7247c8818d_research.md`

## `sources/bpf-next/tools/thermal/thermal-engine/thermal-engine.c`
- Purpose: event-driven thermal monitoring daemon using the thermal netlink library.
- Important symbols: `struct options`, `struct thermal_data`, many callback functions for thermal zone/trip/cdev/governor/threshold events, `ops` callback table, `thermal_event()`, `options_init()`, `main()`.
- Dependencies: external `thermal.h` library API (`thermal_init`, `thermal_zone_discover`, `thermal_events_handle`, `thermal_cmd_*`, iterators), plus shared logging/mainloop utilities.
- Integration role: demonstrates and operationalizes the thermal userspace library by subscribing to events, discovering zones, installing thresholds, and logging state changes.
- Risks: several callbacks assume lookup success, e.g. `thermal_zone_find_by_id()` results are dereferenced without null checks. `gov_change()` uses `strcpy()` into `tz->governor` with no visible bounds enforcement.
- Study notes: the startup flow is discover zones, flush/add thresholds, print current state, then attach the thermal event fd to the epoll mainloop.
