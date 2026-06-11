# Research: sources/bpf-next/drivers/hwmon/scmi-hwmon.c

Source group: `group-001896-f0098f779770`
Grouped report: `Docs/researches/groups/group-001896-f0098f779770_research.md`

## `sources/bpf-next/drivers/hwmon/scmi-hwmon.c`
- Purpose: generic hwmon and thermal frontend for SCMI sensor protocol devices.
- Important symbols: `sensor_ops` from `SCMI_PROTOCOL_SENSOR`; `scmi_hwmon_scale()` converts SCMI sensor scale metadata into hwmon units; `scmi_sensors->info[type]` stores per-hwmon-type sensor pointers.
- Dependencies/config: SCMI protocol layer, hwmon, thermal zone registration, dynamic channel creation.
- Integration role: probe enumerates all SCMI sensors, groups supported classes into hwmon channel arrays, registers the hwmon device, enables temperature sensors via `config_set`, and optionally binds them to thermal zones.
- Risks/study notes: scaling rejects absurd exponents beyond 19 powers of ten; thermal enabling loop uses `config_set(ph, i, ...)`, so it assumes enumeration index and sensor ID align enough for that API usage; only temperature/voltage/current/power/energy classes are surfaced.
