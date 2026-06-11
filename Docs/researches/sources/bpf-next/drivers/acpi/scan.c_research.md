# Research: sources/bpf-next/drivers/acpi/scan.c

Source group: `group-001036-2f8062dbe2c5`
Grouped report: `Docs/researches/groups/group-001036-2f8062dbe2c5_research.md`

## `sources/bpf-next/drivers/acpi/scan.c`
- Purpose: core ACPI namespace scanner/enumerator; turns ACPICA handles into `struct acpi_device` objects, tracks dependencies, handles hotplug/eject/offline flows, and performs default enumeration into platform/auxiliary devices.
- Important symbols/configuration: global lists/locks (`acpi_dep_list`, `acpi_scan_handlers_list`, `acpi_bus_id_list`, `acpi_wakeup_device_list`); `acpi_add_single_object()` creates and initializes `acpi_device`; `acpi_bus_scan()` runs a two-pass enumeration to defer `_DEP` consumers; `acpi_bus_attach()` binds scan handlers/drivers and triggers default enumeration; `acpi_scan_hot_remove()` and related helpers coordinate offline/eject/_OST reporting.
- Dependencies/integration: depends heavily on ACPICA (`acpi_walk_namespace`, `_STA/_DEP/_EJ0/_LCK/_PRW/_CCA`, table access), kernel device core, IOMMU setup, PM/resource helpers, CSI-2/MIPI helpers, dock handling, and hotplug workqueues; other ACPI subsystems register scan handlers through `acpi_scan_add_handler*()`.
- Risks/study notes: concurrency is central here, with separate scan/device/dependency/hotplug locks and async dependency clearing; device objects can be invalidated by setting `handle = INVALID_ACPI_HANDLE` before async deletion; resource reservation for generic system devices is intentionally delayed to `fs_initcall`; special-case heuristics exist for synthetic HIDs, serial-bus child enumeration, SPCR UART hiding, and ignored/honored `_DEP` suppliers.
