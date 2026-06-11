# Research: sources/bpf-next/include/linux/thermal.h

Source group: `group-003818-a500db819072`
Grouped report: `Docs/researches/groups/group-003818-a500db819072_research.md`

## `sources/bpf-next/include/linux/thermal.h`
- Purpose: main thermal framework interface for thermal zones, trips, cooling devices, notifications, and OF helpers.
- Important symbols: constants like `THERMAL_TEMP_INVALID`, `THERMAL_NO_LIMIT`; enums `thermal_trend`, `thermal_notify_event`; structs `thermal_trip`, `cooling_spec`, `thermal_zone_device_ops`, `thermal_cooling_device_ops`, `thermal_cooling_device`, `thermal_zone_params`; registration/update/query APIs for zones and cooling devices.
- Dependencies: OF, IDR, device model, sysfs, workqueues, UAPI thermal definitions; behavior varies with `CONFIG_THERMAL` and `CONFIG_THERMAL_OF`.
- Integration role: platform thermal drivers register zones/trips and callbacks; cooling-device drivers register throttling actuators; framework binds them and surfaces state to sysfs/hwmon/userspace.
- Risks/study notes: many helpers degrade to `ERR_PTR(-ENODEV)` or no-ops when thermal support is disabled; `struct thermal_trip` includes writable-flag bits that matter for sysfs mutability; study should track zone/device locking and binding semantics in implementation files.
