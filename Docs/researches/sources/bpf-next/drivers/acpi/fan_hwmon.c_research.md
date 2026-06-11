# Research: sources/bpf-next/drivers/acpi/fan_hwmon.c

Source group: `group-001032-fa1be9d0d688`
Grouped report: `Docs/researches/groups/group-001032-fa1be9d0d688_research.md`

## `sources/bpf-next/drivers/acpi/fan_hwmon.c`
- Purpose: hwmon frontend for ACPI fans, exposing speed and, when possible, target speed and power.
- Important symbols/config: visibility filter `acpi_fan_hwmon_is_visible()`, read callback `acpi_fan_hwmon_read()`, registration helper `devm_acpi_fan_create_hwmon()`.
- Dependencies: hwmon core, `acpi_fan_get_fst()`, `struct acpi_fan`/`struct acpi_fan_fps`, Linux unit conversion via `MICROWATT_PER_MILLIWATT`.
- Integration role: supplements `fan_core.c` with standard hwmon attributes and notification forwarding (`acpi_fan_notify_hwmon`).
- Risks: `fan_target` and power are only valid when current `_FST.control` matches a discrete `_FPS.control`; fine-grained mode intentionally exposes less. Conversion guards overflow, but missing/invalid firmware data maps to device errors.
- Study notes: this layer is read-only; actual control remains via thermal cooling device and `_FSL`.
