# Research: sources/bpf-next/drivers/hwmon/gl518sm.c

Source group: `group-001884-b9e28aaead2b`
Grouped report: `Docs/researches/groups/group-001884-b9e28aaead2b_research.md`

## `sources/bpf-next/drivers/hwmon/gl518sm.c`
Purpose: legacy I2C hwmon driver for the Genesys Logic GL518SM chip, exporting voltages, temperature, fan speeds/dividers, alarms, and beep controls via classic sysfs attributes.

Important symbols/configuration: register constants `GL518_REG_*`; conversion helpers/macros for temp, fan, voltage, and beep masks; `struct gl518_data` caches raw register values and selected chip revision (`gl518sm_r00` vs `gl518sm_r80`); `gl518_update_device()` refreshes cache every 1.5 seconds; large macro families `show(...)`, `set(...)`, and `set_bits(...)` generate repetitive sysfs handlers.

Dependencies/integration: uses SMBus byte/word transactions, with explicit swapped-word helpers because the chip uses high-byte-first ordering opposite SMBus convention. Registers with `devm_hwmon_device_register_with_groups()`, so it bypasses the newer `hwmon_chip_info` channel model and keeps hand-written sysfs layout.

Risks: many write paths ignore return values from `gl518_write_value()`, so I/O failures may not propagate. Macro-generated handlers are compact but harder to audit. Revision `r00` lacks some voltage inputs, handled by conditionally adding `gl518_group_r80`.

Study notes: useful for understanding older hwmon style before the standardized `hwmon_ops` channel API. The driver also shows how fan thresholds interact with alarm/beep masking logic.
