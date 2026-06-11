# Research: sources/bpf-next/drivers/thermal/testing/thermal_testing.h

Source group: `group-003367-327d3fb67327`
Grouped report: `Docs/researches/groups/group-003367-327d3fb67327_research.md`

## `sources/bpf-next/drivers/thermal/testing/thermal_testing.h`
- Purpose: tiny shared header for the testing facility.
- Important symbols: global debugfs root `d_testing` and lifecycle APIs `tt_add_tz()`, `tt_del_tz()`, `tt_zone_add_trip()`, `tt_zone_reg()`, `tt_zone_unreg()`, `tt_zone_cleanup()`.
- Dependencies: callers need debugfs types visible.
- Integration role: decouples command parsing (`command.c`) from template/zone implementation (`zone.c`).
- Risks: no internal structure declarations, so cross-file contracts are purely by function semantics.
- Study notes: minimal surface area suggests the testing subsystem is intentionally private to this directory.
