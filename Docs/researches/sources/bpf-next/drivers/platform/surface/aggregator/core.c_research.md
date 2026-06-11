# Research: sources/bpf-next/drivers/platform/surface/aggregator/core.c

Source group: `group-003076-9c36fd77d95d`
Grouped report: `Docs/researches/groups/group-003076-9c36fd77d95d_research.md`

## `sources/bpf-next/drivers/platform/surface/aggregator/core.c`
- Purpose: top-level `serdev` driver for the Surface Serial Hub, responsible for creating, starting, exposing, and tearing down the SSAM controller.
- Important symbols: global controller accessors (`ssam_get_controller()`, `ssam_client_link()`, `ssam_client_bind()`), `ssam_serial_hub_probe()/remove()/shutdown()`, PM callbacks, firmware-version sysfs group, and module init/exit.
- Dependencies: serdev, ACPI/OF probing, GPIO mappings, controller/bus helpers, tracepoints, and packet/event cache init functions from other local layers.
- Integration role: glue between the physical SSH transport device and the logical controller subsystem. It registers the bus, packet/event caches, the serdev driver, and on DT systems manually creates a platform hub device.
- Risks: the single static `__ssam_controller` implies one global controller instance model; PM handling currently uses display-off/display-on as a proxy for quiescing events, with comments noting missing richer display-state integration.
- Study notes: probe order is deliberate: initialize controller, open/configure serdev, start controller, issue initial EC notifications, create sysfs, set up IRQ, then publish the global controller reference. Remove reverses that order and clears the global reference first.
