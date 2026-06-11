# Research: sources/bpf-next/drivers/acpi/power.c

Source group: `group-001034-dc48b737b2ed`
Grouped report: `Docs/researches/groups/group-001034-dc48b737b2ed_research.md`

## `sources/bpf-next/drivers/acpi/power.c`
Purpose: Core ACPI Power Resource management. It discovers power-resource objects, tracks reference counts/state, links them to devices, manages wake resources, and exposes sysfs links.

Important symbols/configuration:
- `struct acpi_power_resource` wraps an `acpi_device`, power-resource metadata (`system_level`, `order`), refcount/state, a mutex, and dependent devices.
- `struct acpi_power_resource_entry` is the per-list linkage used in device D-state and wakeup resource lists.
- Global ordered list `acpi_power_resource_list` plus DMI quirks for HP EliteBook and systems that must keep unused resources on.

Dependencies/integration:
- Consumes `_ON`, `_OFF`, `_STA`, `_DSW`, `_PSW`, and package references from `_PRx` / wakeup resource data.
- Integrates with generic ACPI device power state tracking, runtime PM (`pm_request_resume`), and sysfs exposure for power-resource dependencies.
- Exported helpers include extraction/list management, wakeup power control, inferred state computation, and transition routines.

Risks:
- Resource ordering is critical; list add preserves ascending `order`, while power-off walks reverse order.
- State caching (`resource->state`) can become stale and is reset to unknown on method failures.
- Shared resources can runtime-resume dependents when powered on; this is powerful but cross-device side-effect-heavy.
- Quirk paths deliberately violate normal “turn off unused resources” logic for broken firmware.

Study notes:
- `acpi_extract_power_resources()` deduplicates duplicate references inside an ACPI package before creating list entries.
- Wakeup preparation increments `prepare_count`; repeated enable/disable calls are reference-counted.
- `acpi_add_power_resource()` dynamically creates synthetic `acpi_device`s for power-resource objects and attaches a `resource_in_use` sysfs file.
