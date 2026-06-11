# Research: sources/bpf-next/drivers/thermal/thermal_core.c

Source group: `group-003367-327d3fb67327`
Grouped report: `Docs/researches/groups/group-003367-327d3fb67327_research.md`

## `sources/bpf-next/drivers/thermal/thermal_core.c`
- Purpose: main thermal framework implementation covering governor lifecycle, zone/cooling-device registration, trip crossing logic, polling, PM handling, sysfs-class registration, and object binding.
- Important symbols: global lists/IDAs/workqueue, `thermal_register_governor()`, `thermal_set_governor()`, `__thermal_zone_device_update()`, `thermal_zone_handle_trips()`, `thermal_zone_device_register_with_trips()`, `__thermal_cooling_device_register()`, PM helpers `thermal_pm_prepare()/complete()`.
- Dependencies: `thermal_core.h`, hwmon bridge, netlink, thresholds, debugfs, kernel device model, workqueues, list/IDA infrastructure.
- Integration role: this is the hub all drivers above feed into. It owns thermal zone and cooling device objects, binds cooling devices to trips, drives governor callbacks, emits notifications/debug updates, and manages polling or recheck backoff around sensor failures.
- Risks: concurrency is intricate: multiple locks (`thermal_list_lock`, `thermal_governor_lock`, per-zone, per-cdev), delayed work reuse during resume, and state flags (`INIT`, `SUSPENDED`, `RESUMING`, `EXIT`) must stay coherent. Temperature read failures can eventually disable a zone after exponential backoff.
- Study notes: the trip-list partitioning (`trips_high`, `trips_reached`, `trips_invalid`) is the core algorithmic idea to understand; most higher-level behavior reduces to moving `thermal_trip_desc` nodes between those lists and then notifying governors/userspace.
