# Research: sources/bpf-next/drivers/base/driver.c

Source group: `group-001054-89e09c621558`
Grouped report: `Docs/researches/groups/group-001054-89e09c621558_research.md`

## `sources/bpf-next/drivers/base/driver.c`
- Purpose: higher-level driver management helpers: iterate bound devices, manage driver sysfs files/groups, and register/unregister drivers with buses.
- Important symbols: `driver_set_override()`, `driver_for_each_device()`, `driver_find_device()`, `driver_create_file()/remove_file()`, `driver_add_groups()/remove_groups()`, `driver_register()`, `driver_unregister()`.
- Dependencies: driver-private klist data (`drv->p->klist_devices`), sysfs, bus registration helpers (`bus_add_driver`, `bus_remove_driver`, `driver_find`), and deferred-probe timeout extension.
- Integration role: sits above bus-specific code and below subsystem drivers; `driver_register()` is the main public entry into the core bind machinery for a new `struct device_driver`.
- Risks / study notes: `driver_register()` warns when both bus-level and driver-level probe/remove/shutdown hooks are populated; duplicate driver names on the same bus are rejected; override strings are length-limited for later sysfs emission safety.
