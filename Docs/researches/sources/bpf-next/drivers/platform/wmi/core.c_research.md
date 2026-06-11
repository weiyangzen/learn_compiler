# Research: sources/bpf-next/drivers/platform/wmi/core.c

Source group: `group-003078-3f3d703010e1`
Grouped report: `Docs/researches/groups/group-003078-3f3d703010e1_research.md`

## `sources/bpf-next/drivers/platform/wmi/core.c`
- Purpose: ACPI-WMI mapper core implementing the WMI bus, GUID discovery from `_WDG`, device instantiation, sysfs/uevent exposure, event delivery, and both deprecated GUID-string APIs and newer `wmidev_*` APIs.
- Important symbols: `guid_block` mirrors firmware `_WDG` entries; `wmi_block` wraps a `wmi_device` plus ACPI metadata, notify lock, legacy handler, and duplicate-GUID flags. Device types split into event/method/data with different sysfs groups.
- Integration role: probes ACPI `PNP0C14`, creates a `wmi_bus-*` parent device, parses `_WDG`, registers child WMI devices, and dispatches ACPI notify events through `_WED` to bound WMI drivers and legacy handlers. Exports a large ABI used by vendor WMI drivers under `drivers/platform/x86`.
- Dependencies/configuration: ACPI object evaluation, GUID parsing, `CONFIG_ACPI_WMI_LEGACY_DEVICE_NAMES`, IDA for device IDs, device links to delay consumer probing until all child WMI devices exist.
- Risks: many legacy entry points collapse errors to generic `AE_ERROR`/`-EIO`, hiding root causes. `parse_wdg()` skips bad GUID blocks and continues, so partial firmware breakage may be easy to miss. Duplicate GUIDs are supported, but legacy singleton assumptions are still enforced for older drivers.
- Study notes: study order should be `parse_wdg()` -> `wmi_create_device()` -> `wmi_dev_probe()` -> `wmi_notify_device()`. The helper file `marshalling.c` is effectively part of the modern ABI layer for method/data/event payloads.
