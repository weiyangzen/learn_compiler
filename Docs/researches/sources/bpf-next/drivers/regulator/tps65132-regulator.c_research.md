# Research: sources/bpf-next/drivers/regulator/tps65132-regulator.c

Source group: `group-003133-cc117772833c`
Grouped report: `Docs/researches/groups/group-003133-cc117772833c_research.md`

## `sources/bpf-next/drivers/regulator/tps65132-regulator.c`
Purpose: Dual-output TPS65132 bias regulator driver for positive/negative panel rails, combining regmap voltage programming with optional enable and active-discharge GPIO control per output. Important symbols are `tps65132_regulator_enable/disable/is_enabled()`, `tps65132_of_parse_cb()`, the two `TPS65132_REGULATOR_DESC()` entries, and active discharge metadata in each descriptor. Dependencies/integration: i2c/regmap/regulator core, OF per-regulator GPIO lookup (`enable`, `active-discharge`) and `ti,active-discharge-time-us`. Risks/study notes: without enable GPIO the driver reports regulators as always enabled; regmap access table explicitly marks the gap before `0xFF` as inaccessible, which matters for debug/readback assumptions.
