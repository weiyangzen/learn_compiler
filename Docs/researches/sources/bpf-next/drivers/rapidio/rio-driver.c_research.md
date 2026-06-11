# Research: sources/bpf-next/drivers/rapidio/rio-driver.c

Source group: `group-003118-c44f191772e2`
Grouped report: `Docs/researches/groups/group-003118-c44f191772e2_research.md`

## `sources/bpf-next/drivers/rapidio/rio-driver.c`
- Purpose: RapidIO bus/driver core glue for matching devices to drivers, probing/removal/shutdown, uevents, and bus/class registration.
- Important symbols: `rio_match_device()`, `rio_device_probe/remove/shutdown()`, exported refcount helpers `rio_dev_get/put()`, `rio_register_driver()/rio_unregister_driver()`, `rio_mport_class`, and `rio_bus_type`.
- Dependencies/integration: underpins the whole RapidIO subsystem by registering `rio_bus_type` and `rio_mport_class` at `postcore_initcall`; device objects created elsewhere attach through `rio_attach_device()`.
- Risks/study notes: ownership/refcount flow matters: probe takes a device reference before calling driver `probe`, remove clears `rdev->driver` then drops the reference; bus matching uses both vendor/device and assembly IDs, and uevents publish the RapidIO modalias used for module autoloading.
