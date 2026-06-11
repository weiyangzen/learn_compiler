# Research: sources/bpf-next/drivers/platform/surface/aggregator/bus.c

Source group: `group-003076-9c36fd77d95d`
Grouped report: `Docs/researches/groups/group-003076-9c36fd77d95d_research.md`

## `sources/bpf-next/drivers/platform/surface/aggregator/bus.c`
- Purpose: implements the `surface_aggregator` bus, SSAM client-device lifetime, matching, uevent/modalias generation, and firmware-node-driven child registration.
- Important symbols: `ssam_device_type`, `ssam_device_alloc()`, `ssam_device_add()/remove()`, `ssam_device_id_match()`, `__ssam_device_driver_register()`, `ssam_bus_register()`, and `__ssam_register_clients()/ssam_remove_clients()`.
- Dependencies: Linux driver core, firmware node helpers, and public SSAM controller/device headers; uses `ssam_controller_get/put()` to tie device lifetime to controller lifetime.
- Integration role: gives non-ACPI/non-autodiscovered SSAM devices a proper bus and modalias (`ssam:d..c..t..i..f..`) so dedicated client drivers can bind cleanly.
- Risks: `ssam_bus_match()` assumes `sdrv->match_table` is usable; client add/remove correctness depends on controller state locking and correct parentage/device-link setup.
- Study notes: node naming convention is strict: child firmware nodes must be named `ssam:<uid>`, where UID parses as five hex bytes separated by colons.
