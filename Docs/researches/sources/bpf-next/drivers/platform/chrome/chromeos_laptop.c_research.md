# Research: sources/bpf-next/drivers/platform/chrome/chromeos_laptop.c

Source group: `group-003070-6250ee339a04`
Grouped report: `Docs/researches/groups/group-003070-6250ee339a04_research.md`

## `sources/bpf-next/drivers/platform/chrome/chromeos_laptop.c`
Legacy Chromebook helper that instantiates missing I2C devices or adds software-node properties based on DMI/ACPI heuristics. Core data models are `struct i2c_peripheral`, `struct acpi_peripheral`, large static DMI tables, the I2C bus notifier, and the preparation/cleanup helpers. It integrates with DMI, ACPI, I2C adapter/client hotplug, software nodes, and late `device_attach()` reprobe. Risks/study notes: behavior is heavily table-driven and platform-fragile by design; adapter matching depends on string prefixes and optional PCI IDs; it mutates runtime device topology rather than owning hardware directly.
