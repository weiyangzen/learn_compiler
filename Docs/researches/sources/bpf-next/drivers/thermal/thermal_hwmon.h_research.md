# Research: sources/bpf-next/drivers/thermal/thermal_hwmon.h

Source group: `group-003367-327d3fb67327`
Grouped report: `Docs/researches/groups/group-003367-327d3fb67327_research.md`

## `sources/bpf-next/drivers/thermal/thermal_hwmon.h`
- Purpose: public thermal-hwmon bridge declarations plus no-op stubs when `CONFIG_THERMAL_HWMON` is off.
- Important symbols: `thermal_add_hwmon_sysfs()`, `devm_thermal_add_hwmon_sysfs()`, `thermal_remove_hwmon_sysfs()`.
- Dependencies: thermal types and Kconfig.
- Integration role: allows drivers and the core to opt into hwmon exposure without open-coding config checks.
- Risks: disabled builds silently skip hwmon creation, so functionality depending on hwmon userspace visibility must tolerate absence.
- Study notes: very small header; most behavior lives entirely in `thermal_hwmon.c`.
