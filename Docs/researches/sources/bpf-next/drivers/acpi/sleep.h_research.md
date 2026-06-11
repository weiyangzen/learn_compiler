# Research: sources/bpf-next/drivers/acpi/sleep.h

Source group: `group-001036-2f8062dbe2c5`
Grouped report: `Docs/researches/groups/group-001036-2f8062dbe2c5_research.md`

## `sources/bpf-next/drivers/acpi/sleep.h`
- Purpose: shared ACPI sleep/wakeup declarations used by other ACPI drivers.
- Important symbols: wake-device control prototypes, exported globals `acpi_wakeup_device_list` and `acpi_device_lock`, s2idle lifecycle hooks, `acpi_sleep_default_s3`, and inline `acpi_set_waking_vector()` wrapper over `acpi_set_firmware_waking_vector()`.
- Dependencies/integration: bridges sleep code with scan/device code and any subsystem needing ACPI wake-device coordination or s2idle hooks.
- Risks/study notes: header intentionally exposes global synchronization/state from the core ACPI PM path; `acpi_sleep_default_s3` becomes a constant macro when ACPI sleep is disabled.
