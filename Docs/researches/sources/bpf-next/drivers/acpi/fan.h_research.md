# Research: sources/bpf-next/drivers/acpi/fan.h

Source group: `group-001032-fa1be9d0d688`
Grouped report: `Docs/researches/groups/group-001032-fa1be9d0d688_research.md`

## `sources/bpf-next/drivers/acpi/fan.h`
- Purpose: shared definitions for ACPI fan support spanning driver, sysfs attributes, and optional hwmon integration.
- Important symbols/config: `ACPI_FAN_DEVICE_IDS`; data carriers `struct acpi_fan_fps`, `struct acpi_fan_fif`, `struct acpi_fan_fst`, `struct acpi_fan`; validators `acpi_fan_speed_valid()` / `acpi_fan_power_valid()`.
- Dependencies: ACPI handles, thermal cooling devices, conditional HWMON support via `IS_REACHABLE(CONFIG_HWMON)`.
- Integration role: common contract for `fan_core.c`, `fan_attr.c`, and `fan_hwmon.c`.
- Risks: validation helpers only reject `>= U32_MAX`; caller still must handle overflow when converting to Linux types/units.
- Study notes: this header exposes the firmware model: `_FIF` capabilities, `_FPS` performance states, `_FST` live status.
