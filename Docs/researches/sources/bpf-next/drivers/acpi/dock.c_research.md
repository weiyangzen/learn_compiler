# Research: sources/bpf-next/drivers/acpi/dock.c

Source group: `group-001031-c2b46ce883b1`
Grouped report: `Docs/researches/groups/group-001031-c2b46ce883b1_research.md`

## `sources/bpf-next/drivers/acpi/dock.c`
- ACPI dock station driver that tracks dock stations and dependent devices, executes docking methods (`_DCK`, `_LCK`, `_EJ0`), emits sysfs/uevents, and forwards hotplug/fixup callbacks to dependent ACPI devices.
- Important symbols are `struct dock_station`, the dependent-device list helpers, `dock_notify()`, `handle_eject_request()`, `hotplug_dock_devices()`, and `acpi_dock_add()` which creates a `platform_device` named `dock` with dock-specific sysfs files.
- Integration/risk notes: it relies on ACPI hotplug context callbacks stored in `adev->hp`, uses `acpi_bus_scan()`/`acpi_bus_trim()` for enumeration changes, and visible state management is mostly list/global-flag based with little local locking, so event ordering and external serialization matter.
