# Research: sources/bpf-next/drivers/thermal/max77620_thermal.c

Source group: `group-003364-264d8a86024b`
Grouped report: `Docs/researches/groups/group-003364-264d8a86024b_research.md`

## `sources/bpf-next/drivers/thermal/max77620_thermal.c`
Max77620 PMIC “thermal” driver that infers die temperature from two alarm status bits rather than reading a real temperature sensor and reports coarse values of 100C/120C/140C. Integration is through parent regmap access, OF thermal zone registration, and two shared IRQs that log warnings and refresh the zone; the main study note is that this is threshold-state reporting, not continuous temperature measurement.
