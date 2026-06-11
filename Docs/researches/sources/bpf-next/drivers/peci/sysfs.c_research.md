# Research: sources/bpf-next/drivers/peci/sysfs.c

Source group: `group-002967-448983bcad4c`
Grouped report: `Docs/researches/groups/group-002967-448983bcad4c_research.md`

## `sources/bpf-next/drivers/peci/sysfs.c`
Purpose: sysfs glue for PECI bus/device management.

Important symbols/configuration: bus attribute `rescan` accepts a boolean and re-runs `peci_controller_scan_devices()` on every controller attached to `peci_bus_type`; device attribute `remove` accepts a boolean and self-removes the sysfs file before calling `peci_device_destroy()`.

Dependencies: PECI bus/controller/device types and standard sysfs helpers.

Integration role: operational interface for userspace-triggered rescans and device removal.

Risks: rescans are global across the whole PECI bus, not per-controller; the interface is intentionally minimal and trusts userspace boolean writes rather than richer policy.

Study notes: this file pairs with `core.c` and `device.c` to expose discovery/removal lifecycle externally.
