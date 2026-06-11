# Research: sources/bpf-next/drivers/greybus/core.c

Source group: `group-001851-ff76e64382f1`
Grouped report: `Docs/researches/groups/group-001851-ff76e64382f1_research.md`

## `sources/bpf-next/drivers/greybus/core.c`
- Purpose: registers the Greybus bus, boot-time disable switch, driver matching, probe/remove/shutdown hooks, and core init/exit sequencing.
- Important symbols/config: `nogreybus` module/core param; `greybus_bus_type`; `greybus_register_driver()`/`greybus_deregister_driver()`; `GB_BUNDLE_AUTOSUSPEND_MS`.
- Dependencies: Greybus device types (`greybus_*_type`), bundle ID tables, runtime PM, `gb_control_bundle_activate()/deactivate()`, `gb_hd_init()/exit()`, `gb_operation_init()/exit()`, debugfs init/cleanup, tracepoint synchronization.
- Integration role: this is the bus-level glue between transport-backed host devices, interfaces/bundles, and protocol drivers.
- Risks: driver matching only uses static `id_table` and explicitly lacks dynamic IDs; probe/remove expect bundle drivers to clean up all connections or trigger `WARN_ON`; runtime-PM semantics are strict and delegated partly to bundle drivers; `uevent` support for bundle loading is still marked `FIXME`.
- Study notes: probe activates the bundle before calling driver `probe()`, enables runtime PM on the bundle device, and leaves interface-level PM balanced with a final `pm_runtime_put()`.
