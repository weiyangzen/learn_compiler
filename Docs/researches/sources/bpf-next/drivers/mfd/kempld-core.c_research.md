# Research: sources/bpf-next/drivers/mfd/kempld-core.c

Source group: `group-002290-f3c9eac0a4b1`
Grouped report: `Docs/researches/groups/group-002290-f3c9eac0a4b1_research.md`

## `sources/bpf-next/drivers/mfd/kempld-core.c`
Purpose: core driver for Kontron PLD devices, handling low-level indexed I/O access, mutex arbitration with firmware, PLD info discovery, sysfs exposure, and feature-based child registration.  
Important symbols/configuration: exported `kempld_read{8,16,32}` / `write{8,16,32}` and mutex helpers, generic info/registration callbacks in `kempld_platform_data_generic`, huge DMI table plus `force_device_id`, and feature-mask to child-name mapping.  
Dependencies/integration: platform device may come from DMI-created synthetic device or ACPI `KEM0000`/`KEM0001`; child drivers are `"kempld-i2c"`, `"kempld-wdt"`, `"kempld-gpio"`, `"kempld-uart"`.  
Risks/study notes: hardware mutex handling is essential and partly board-specific; detection logic tries DMI and ACPI in parallel and intentionally rejects duplicate ACPI probing when a DMI-created device already exists.
