# Research: sources/bpf-next/drivers/macintosh/ams/ams-pmu.c

Source group: `group-002068-3fe36ad6bad3`
Grouped report: `Docs/researches/groups/group-002068-3fe36ad6bad3_research.md`

## `sources/bpf-next/drivers/macintosh/ams/ams-pmu.c`
- Purpose: PMU-based backend for Apple Motion Sensor hardware.
- Important symbols/config: PMU register definitions, `ams_pmu_cmd` read from OF `reg`, sync wrappers `ams_pmu_set_register()/get_register()`, IRQ control helpers.
- Dependencies/integration: uses `pmu_request()` over the ADB/PMU path, fills `ams_info` callbacks, and then attaches via `ams_sensor_attach()`.
- Risks/study notes: register accessor helpers use a static `adb_request`, so they rely on serialized task-context use; PMU request failures often degrade to silent zero/default values.
