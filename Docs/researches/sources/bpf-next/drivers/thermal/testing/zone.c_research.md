# Research: sources/bpf-next/drivers/thermal/testing/zone.c

Source group: `group-003367-327d3fb67327`
Grouped report: `Docs/researches/groups/group-003367-327d3fb67327_research.md`

## `sources/bpf-next/drivers/thermal/testing/zone.c`
- Purpose: implements thermal zone templates, trip templates, debugfs backing files, and dynamic registration of synthetic thermal zones for testing the thermal core.
- Important symbols: `tt_thermal_zone`, `tt_trip`, `tt_work`, `tt_add_tz()`, `tt_del_tz()`, `tt_zone_add_trip()`, `tt_zone_register_tz()`, `tt_zone_get_temp()`, `tt_zone_cleanup()`.
- Dependencies: debugfs, IDA, linked lists, workqueues, thermal core API `thermal_zone_device_register_with_trips()`.
- Integration role: creates a model where debugfs-backed template state can later be turned into a live `test_tz` thermal zone whose temperature is mutated through debugfs and pushed into the core via `thermal_zone_device_update(..., THERMAL_EVENT_TEMP_SAMPLE)`.
- Risks: debugfs mutations are intentionally deferred to workqueue context because direct debugfs manipulation from debugfs writes is considered synchronization-sensitive; manual `refcount` management plus async work means lifetime bugs are the main thing to audit.
- Study notes: good reference for in-kernel testing patterns around thermal trips, especially how writable `struct thermal_trip` data can be exercised through the sysfs paths created by the real thermal core.
