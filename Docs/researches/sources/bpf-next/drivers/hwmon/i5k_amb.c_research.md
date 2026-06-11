# Research: sources/bpf-next/drivers/hwmon/i5k_amb.c

Source group: `group-001884-b9e28aaead2b`
Grouped report: `Docs/researches/groups/group-001884-b9e28aaead2b_research.md`

## `sources/bpf-next/drivers/hwmon/i5k_amb.c`
Purpose: legacy hwmon/platform driver for Intel 5000/5400 FB-DIMM AMB temperature sensors accessed through chipset MMIO windows rather than individual device enumeration.

Important symbols/configuration: `struct i5k_amb_data` stores MMIO base/length, per-channel AMB presence bitmaps, and a dynamically allocated array of custom sensor attributes; helper address builders like `amb_reg_temp_min()` map an AMB index to the correct MMIO offset; `i5k_amb_hwmon_init()` walks the presence maps and manually creates six sysfs files per populated AMB (`label`, `input`, `min`, `mid`, `max`, `alarm`).

Dependencies/integration: finds companion PCI devices to discover MMIO base and DIMM presence, then creates a singleton platform device/driver pair and registers a deprecated-style hwmon device with `hwmon_device_register()`. It bypasses the modern `hwmon_chip_info` API entirely and manages sysfs files itself.

Risks: explicitly ignores the high presence bit per channel due to documented hardware behavior, which may hide a 16th DIMM. Resource management is older/manual: raw `request_mem_region`, `ioremap`, manual file creation/removal, manual kfree. Since sysfs names are generated dynamically, partial-init cleanup paths matter.

Study notes: this is an old-style hwmon driver and a good contrast with `hwmon.c`’s newer channel-based model. The interesting part is the chipset-level discovery path rather than the simple temperature byte reads.
