# Research: sources/bpf-next/drivers/hwmon/lineage-pem.c

Source group: `group-001886-b998161f702f`
Grouped report: `Docs/researches/groups/group-001886-b998161f702f_research.md`

## `sources/bpf-next/drivers/hwmon/lineage-pem.c`
- Purpose: I2C hwmon driver for Lineage Compact Power Line power-entry modules using vendor-specific block commands rather than generic PMBus telemetry.
- Important symbols/config: PEM command constants, cached `struct pem_data`, `pem_read_block()`, `pem_update_device()`, and the conversion helpers `pem_get_data()`, `pem_get_input()`, `pem_get_fan()`.
- Dependencies/integration: SMBus block reads plus write-byte support, old-style hwmon sysfs attribute groups, and client attachment behind a PCA9541 master selector as noted in the file header.
- Risks: support detection treats all-zero input/fan blocks as “unsupported”; `PEM_CLEAR_INFO_FLAGS` write in the periodic update path is not checked; telemetry is read-only and vendor-specific, so ABI meaning is tightly coupled to the documented byte layouts.
- Study notes: probe conditionally adds extra attribute groups only if live reads suggest input power/voltage and fan speed features exist. The one-second cache plus info-flag clearing defines the normal refresh behavior.
