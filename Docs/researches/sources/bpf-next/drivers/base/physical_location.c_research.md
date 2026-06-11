# Research: sources/bpf-next/drivers/base/physical_location.c

Source group: `group-001055-e201dd0a96c3`
Grouped report: `Docs/researches/groups/group-001055-e201dd0a96c3_research.md`

## `sources/bpf-next/drivers/base/physical_location.c`
- Purpose: populates and exposes a device’s ACPI-derived physical-location metadata in sysfs.
- Important symbols/config: `dev_add_physical_location()`, `dev_attr_physical_location_group`, and the attribute show functions for `panel`, `vertical_position`, `horizontal_position`, `dock`, `lid`.
- Dependencies/integration: depends on ACPI companion presence and `acpi_get_physical_device_location()`. It allocates `dev->physical_location` and expects some higher-level device setup to attach the exported attribute group.
- Risks: only ACPI-backed devices participate; callers must ensure the allocated `dev->physical_location` is released with normal device lifetime. String mapping is intentionally lossy: unknown enum values become `"unknown"`.
- Study notes: this is pure presentation logic; the real data source is ACPI PLD parsing.
