# Research: sources/bpf-next/drivers/platform/chrome/wilco_ec/core.c

Source group: `group-003072-b1e572f523f3`
Grouped report: `Docs/researches/groups/group-003072-b1e572f523f3_research.md`

## `sources/bpf-next/drivers/platform/chrome/wilco_ec/core.c`
- Purpose: core Wilco EC platform driver that claims I/O regions, initializes MEC/LPC access, allocates shared buffers, and creates child platform devices.
- Important symbols: `wilco_ec_probe()` initializes `struct wilco_ec_device`, calls `cros_ec_lpc_mec_init()`, then registers debugfs, RTC, charger, and telemetry child devices plus LED/sysfs support; `wilco_get_resource()` wraps IORESOURCE_IO acquisition.
- Dependencies/config: ACPI platform device `GOOG000C`, MEC LPC helper from `cros_ec_lpc_mec.h`, Wilco mailbox/LED/sysfs helpers, platform child enumeration.
- Integration role: anchor device for all Wilco EC functionality; other Wilco files hang off the `wilco_ec_device` allocated here.
- Risks: child registration/unwind order is manual; `debugfs_pdev` failure is ignored intentionally, unlike others; telemetry child receives a by-value copy of `struct wilco_ec_device` as platform data, which is subtle.
- Study notes: this file defines the subsystem topology more than protocol details; pair it with `mailbox.c` for actual transport.
