# Research: sources/bpf-next/drivers/acpi/fan_core.c

Source group: `group-001032-fa1be9d0d688`
Grouped report: `Docs/researches/groups/group-001032-fa1be9d0d688_research.md`

## `sources/bpf-next/drivers/acpi/fan_core.c`
- Purpose: main ACPI fan driver. It maps ACPI fan control/status methods to Linux thermal cooling devices, sysfs attributes, notifications, and Microsoft DSM fan extensions.
- Important symbols/config: device IDs from `ACPI_FAN_DEVICE_IDS`; notify code `0x80`; DSM GUID and function IDs; module param `min_trip_distance`; cooling ops (`fan_get_max_state`, `fan_get_cur_state`, `fan_set_cur_state`); ACPI method parsers for `_FST`, `_FIF`, `_FPS`, `_FSL`.
- Dependencies: thermal core, ACPICA method evaluation/extraction, hwmon helper hooks, ACPI netlink event path, platform PM callbacks.
- Integration role: binds ACPI fan devices, optionally supports ACPI 4 fine-grained control/performance states, registers a thermal cooling device, and emits notifications to hwmon and netlink on firmware fan events.
- Risks: firmware interface is loosely validated; malformed `_FIF/_FPS/_FST` returns become `-EINVAL/-EPROTO`. `_FPS` is sorted by speed, so logical state order becomes speed order rather than raw firmware order. DSM trip-point logic assumes Windows-oriented extension semantics and notification behavior.
- Study notes: probe path branches on capabilities: plain ACPI power-state fan vs ACPI 4 fan vs `_FST`/DSM-extended fan. Follow `acpi_fan_probe()` to understand which features appear together.
