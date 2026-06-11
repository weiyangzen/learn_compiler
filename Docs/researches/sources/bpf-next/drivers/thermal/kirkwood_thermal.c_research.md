# Research: sources/bpf-next/drivers/thermal/kirkwood_thermal.c

Source group: `group-003364-264d8a86024b`
Grouped report: `Docs/researches/groups/group-003364-264d8a86024b_research.md`

## `sources/bpf-next/drivers/thermal/kirkwood_thermal.c`
Minimal Marvell Kirkwood temperature sensor driver: read one register, validate the sample bit, convert with a documented linear formula, and expose a tripless thermal zone. Dependencies are just OF resource mapping and the thermal core; study notes are that it has no trip programming or interrupt path and returns `-EIO` if the valid bit is clear.
