# Research: sources/bpf-next/drivers/hwmon/acpi_power_meter.c

Source group: `group-001878-ed3e7d1a74c8`
Grouped report: `Docs/researches/groups/group-001878-ed3e7d1a74c8_research.md`

## `sources/bpf-next/drivers/hwmon/acpi_power_meter.c`
- Purpose: ACPI 4.0 power meter hwmon driver exposing average power, cap, cap limits, averaging interval, trip thresholds, metadata, and optional domain-device links.
- Important symbols/config: ACPI methods `_PMC`, `_PMM`, `_GAI`, `_GHL`, `_PTP`, `_SHL`, `_PAI`, `_PMD`; capability flags (`POWER_METER_CAN_*`), notification codes (`METER_NOTIFY_*`), global knobs `cap_in_hardware` and module param `force_cap_on`.
- Core logic: `read_capabilities` parses `_PMC` into `struct acpi_power_meter_capabilities` plus strings; `update_meter/cap/avg_interval` cache ACPI readings; `set_trip`, `set_cap`, `set_avg_interval` push configuration back; hwmon callbacks gate visibility based on capabilities; ACPI notify handler rebuilds hwmon registration on config changes and emits sysfs/netlink notifications.
- Dependencies/integration: ACPI companion platform driver, hwmon `read/write/is_visible` API plus extra attribute group, DMI whitelist enabling hardware capping, optional ACPI IPMI wait on Dell systems, sysfs symlink export for `_PMD` power-domain devices.
- Risks/study notes: behavior depends on firmware correctness and return semantics of ACPI methods; capability changes trigger unregister/re-register in notification path; “unsafe software power cap” is explicitly hidden unless DMI-approved or forced; several attributes return `"unknown"` instead of numbers when firmware omits values.
