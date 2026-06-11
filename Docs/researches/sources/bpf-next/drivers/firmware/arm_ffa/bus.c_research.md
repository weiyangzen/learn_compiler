# Research: sources/bpf-next/drivers/firmware/arm_ffa/bus.c

Source group: `group-001288-0cd2f3718059`
Grouped report: `Docs/researches/groups/group-001288-0cd2f3718059_research.md`

## `sources/bpf-next/drivers/firmware/arm_ffa/bus.c`
- Purpose: implements the `arm_ffa` Linux bus, FF-A device registration, matching, uevents, sysfs attributes, and driver registration helpers.
- Important symbols/config: `ffa_bus_type`; matching in `ffa_device_match`; UUID-null special handling for FF-A v1.0; exported helpers `ffa_driver_register`, `ffa_device_register`, `ffa_devices_unregister`, `ffa_device_is_valid`.
- Dependencies/integration: depends on public FF-A types from `linux/arm_ffa.h`; devices registered here are later populated by `driver.c` partition discovery and consumed by FF-A client drivers.
- Risks: `ffa_device_is_valid()` walks the bus and does raw pointer comparison, so device lifetime/refcount discipline matters; UUID-null handling intentionally broad-matches and relies on notifier fixup later.
- Study notes: follow `ffa_device_register()` for object lifetime and `ffa_bus_notifier` in `driver.c` for the FF-A v1.0 UUID workaround completion.
