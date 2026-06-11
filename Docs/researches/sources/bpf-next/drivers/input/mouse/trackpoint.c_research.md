# Research: sources/bpf-next/drivers/input/mouse/trackpoint.c

Source group: `group-002028-58a223526bd9`
Grouped report: `Docs/researches/groups/group-002028-58a223526bd9_research.md`

## `sources/bpf-next/drivers/input/mouse/trackpoint.c`
- Purpose: PS/2 TrackPoint driver with variant detection, parameter programming, sysfs tuning attributes, reconnect handling, and optional doubletap enablement on selected Lenovo firmware IDs.
- Important symbols/config: low-level commands `trackpoint_read/write/toggle_bit()`, sysfs attribute generators `TRACKPOINT_*_ATTR`, sync path `trackpoint_sync()`, protocol probe `trackpoint_start_protocol()`, and `trackpoint_detect()`; variant gating uses `TP_VARIANT_*` plus PNP firmware heuristics.
- Dependencies/integration/risk: depends on `psmouse`, `libps2`, serio sysfs/device APIs, and definitions from `trackpoint.h`; integrates by attaching private state to `psmouse`, adding attribute group, and programming non-default hardware parameters on init/reconnect; risk areas are raw register writes/toggles, asymmetric support across non-IBM variants, manual PNP denylist logic for doubletap, and recoverability if firmware/state drift differs from assumptions.
