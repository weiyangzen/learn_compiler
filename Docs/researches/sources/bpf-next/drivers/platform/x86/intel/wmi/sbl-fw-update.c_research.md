# Research: sources/bpf-next/drivers/platform/x86/intel/wmi/sbl-fw-update.c

Source group: `group-003088-68fd7b375601`
Grouped report: `Docs/researches/groups/group-003088-68fd7b375601_research.md`

## `sources/bpf-next/drivers/platform/x86/intel/wmi/sbl-fw-update.c`
Purpose: WMI driver exposing a sysfs knob to request Slim Bootloader firmware update on next reboot. Important symbols: GUID `44FADEB1-B204-40F2-8581-394BBDC1B651`, WMI block helpers `get_fwu_request()/set_fwu_request()`, and `firmware_update_request` sysfs attribute restricted to values `0` or `1`. Dependencies/integration: uses `wmidev_query_block()`/`wmidev_set_block()`, registers as a WMI driver with device groups, and relies on ACPI/WMI firmware implementing block index `0`. Risks/study notes: the driver is deliberately thin and trusts firmware semantics; error handling is direct passthrough from WMI transport, so failures are mostly platform/firmware-specific rather than policy-driven in-driver.
