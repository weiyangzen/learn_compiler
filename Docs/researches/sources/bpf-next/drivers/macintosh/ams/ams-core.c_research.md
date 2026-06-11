# Research: sources/bpf-next/drivers/macintosh/ams/ams-core.c

Source group: `group-002068-3fe36ad6bad3`
Grouped report: `Docs/researches/groups/group-002068-3fe36ad6bad3_research.md`

## `sources/bpf-next/drivers/macintosh/ams/ams-core.c`
- Purpose: Shared AMS core providing orientation-adjusted sensor reads, sysfs exposure, interrupt handling, backend attach/detach, and runtime backend discovery.
- Important symbols/config: global `ams_info`, `ams_sensors()`, sysfs `current`, IRQ worker `ams_worker`, `ams_sensor_attach()/detach()`, module param `verbose`.
- Dependencies/integration: uses PMF IRQ clients, OF platform device creation, and delegates raw sensor access to backend callbacks in `ams_info`.
- Risks/study notes: the `orientation` property is assumed to contain two words with no explicit length check; this file enforces the single-sensor model for the whole machine.
