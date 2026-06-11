# Research: sources/bpf-next/drivers/acpi/acpi_memhotplug.c

Source group: `group-001018-965f294a31f0`
Grouped report: `Docs/researches/groups/group-001018-965f294a31f0_research.md`

## `sources/bpf-next/drivers/acpi/acpi_memhotplug.c`
- Purpose: ACPI memory hotplug scan handler for `PNP0C80` devices. It discovers memory ranges from `_CRS`, registers memory groups, adds/removes memory, and binds memory blocks back to the ACPI device.
- Important symbols: `struct acpi_memory_info`, `struct acpi_memory_device`, `acpi_memory_get_resource()`, `acpi_memory_enable_device()`, `acpi_memory_remove_memory()`, `acpi_memory_hotplug_init()`, and boot param `acpi_no_memhotplug`.
- Dependencies/integration: wired into ACPI scan/hotplug, memory hotplug core (`__add_memory`, `__remove_memory`, memory groups), NUMA node selection, and ACPI device binding helpers.
- Risks/study notes: rollback is intentionally incomplete; the source comments explicitly note partial hot-add cannot be fully undone. Resource coalescing only merges adjacent ranges with identical cache/write-protect attributes.
