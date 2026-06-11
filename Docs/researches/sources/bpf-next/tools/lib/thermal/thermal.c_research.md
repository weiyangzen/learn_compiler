# Research: sources/bpf-next/tools/lib/thermal/thermal.c

Source group: `group-004430-7b1fd952778e`
Grouped report: `Docs/researches/groups/group-004430-7b1fd952778e_research.md`

## `sources/bpf-next/tools/lib/thermal/thermal.c`
Purpose: high-level libthermal helpers for iterating collections, locating zones, discovering full thermal state, and initializing/tearing down the handler. Important symbols: `for_each_thermal_*`, `thermal_zone_find_by_name/id`, `thermal_zone_discover()`, `thermal_init()`, `thermal_exit()`. Dependencies/integration: composes the lower-level command/event/sampling subsystems and their sentinel-terminated arrays. Risks/study notes: `thermal_zone_discover()` returns `NULL` on any later query failure after `thermal_cmd_get_tz()`, so partially built zone arrays are leaked on that path; `thermal_exit()` assumes a fully initialized handler.
