# Research: sources/bpf-next/sound/aoa/soundbus/core.c

Source group: `group-004205-6618e3b7a08a`
Grouped report: `Docs/researches/groups/group-004205-6618e3b7a08a_research.md`

## `sources/bpf-next/sound/aoa/soundbus/core.c`
Implements the generic AOA soundbus device model. Important symbols are ref helpers (`soundbus_dev_get/put`), bus callbacks (`soundbus_probe`, `soundbus_device_remove`, `soundbus_device_shutdown`, `soundbus_uevent`), device registration (`soundbus_add_one/remove_one`), driver registration, and the `soundbus_bus_type`. Dependencies are the device model, OF platform devices/properties, and `sysfs.c`-defined attribute groups. Integration role is to provide a bus that fabric drivers bind to and that transport implementations expose devices on. Risks/study notes: uevent formatting manually walks OF `compatible` strings, add/remove sanity checks assume uninitialized PCM naming, and probe/remove refcounting is explicit.
