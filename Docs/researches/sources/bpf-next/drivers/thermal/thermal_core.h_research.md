# Research: sources/bpf-next/drivers/thermal/thermal_core.h

Source group: `group-003367-327d3fb67327`
Grouped report: `Docs/researches/groups/group-003367-327d3fb67327_research.md`

## `sources/bpf-next/drivers/thermal/thermal_core.h`
- Purpose: private thermal-core header defining internal data structures, helper macros, guards, exported internal APIs, and default governor selection macros.
- Important symbols: `struct thermal_trip_desc`, `struct thermal_governor`, `struct thermal_zone_device`, `struct thermal_instance`, `for_each_trip_desc`, `trip_to_trip_desc`, `DEFINE_GUARD(thermal_zone, ...)`, `THERMAL_GOVERNOR_DECLARE`.
- Dependencies: public thermal API plus internal netlink/threshold/debugfs headers.
- Integration role: establishes the binary/layout contract among thermal core implementation files; especially important are flexible array `trips[]`, per-zone list heads, and function declarations shared across `thermal_core.c`, `thermal_sysfs.c`, `thermal_helpers.c`, and others.
- Risks: structure layout changes here ripple widely; `struct thermal_zone_device` embeds synchronization, work items, state flags, and debug/user-threshold lists, so misuse can create subtle cross-file bugs.
- Study notes: this file is the best map for understanding what pieces of per-zone state the rest of the subsystem manipulates.
