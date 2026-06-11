# Research: sources/bpf-next/drivers/thermal/thermal_sysfs.c

Source group: `group-003367-327d3fb67327`
Grouped report: `Docs/researches/groups/group-003367-327d3fb67327_research.md`

## `sources/bpf-next/drivers/thermal/thermal_sysfs.c`
- Purpose: sysfs interface implementation for thermal zones and cooling devices, including trip attributes and optional statistics.
- Important symbols: zone attrs `type/temp/mode/policy/...`, trip attr handlers `trip_point_*`, `thermal_zone_create_device_groups()`, cooling-device attrs `type/max_state/cur_state`, statistics helpers under `CONFIG_THERMAL_STATISTICS`.
- Dependencies: thermal core internals, kernel sysfs/device infrastructure, optional emulation/statistics configs.
- Integration role: materializes the user-space control surface for thermal objects. Trip temp/hysteresis writes update `struct thermal_trip`, notify userspace, and immediately rerun zone evaluation.
- Risks: writable sysfs attributes can change live trip topology and governor inputs; code carefully guards against invalid temperatures/hysteresis near `THERMAL_TEMP_INVALID`, but semantic mistakes from userspace are still easy. Cooling-device `cur_state_store()` bypasses governor logic and drives the device directly.
- Study notes: this file shows how the new trip-list model stays coherent when trip temperatures/hysteresis change at runtime.
