# Research: sources/bpf-next/drivers/acpi/acpi_platform.c

Source group: `group-001018-965f294a31f0`
Grouped report: `Docs/researches/groups/group-001018-965f294a31f0_research.md`

## `sources/bpf-next/drivers/acpi/acpi_platform.c`
- Purpose: generic ACPI-to-platform-device enumerator.
- Important symbols: `forbidden_id_list`, `acpi_create_platform_device()`, `acpi_platform_fill_resource()`, remove notifier `acpi_platform_device_remove_notify()`, and `acpi_platform_init()`.
- Dependencies/integration: consumes ACPI resources and properties, chooses an appropriate parent device, assigns ACPI fwnodes, and registers `platform_device`s. Also listens for ACPI reconfiguration remove events to unregister matching platform devices.
- Risks/study notes: device creation is intentionally conservative: some IDs are forbidden entirely, and one class is only allowed when `_CRS` is absent. Resource parenting to a PCI parent is an important detail for window/resource accounting.
