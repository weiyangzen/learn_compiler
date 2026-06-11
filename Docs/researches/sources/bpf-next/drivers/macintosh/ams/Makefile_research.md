# Research: sources/bpf-next/drivers/macintosh/ams/Makefile

Source group: `group-002068-3fe36ad6bad3`
Grouped report: `Docs/researches/groups/group-002068-3fe36ad6bad3_research.md`

## `sources/bpf-next/drivers/macintosh/ams/Makefile`
- Purpose: Build rules for the Apple Motion Sensor driver family.
- Important symbols/config: `ams-core.o`, `ams-input.o`, optional `ams-pmu.o` and `ams-i2c.o`, linked into `ams.o`.
- Dependencies/integration: PMU and I2C backends are compiled in conditionally under the same module/object.
- Risks/study notes: the resulting driver is a singleton with backend selection done at runtime in `ams-core.c`.
