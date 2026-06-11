# Research: sources/bpf-next/drivers/regulator/tps6105x-regulator.c

Source group: `group-003133-cc117772833c`
Grouped report: `Docs/researches/groups/group-003133-cc117772833c_research.md`

## `sources/bpf-next/drivers/regulator/tps6105x-regulator.c`
Purpose: Minimal platform regulator frontend for the TPS6105x MFD boost converter when the chip is configured in voltage mode. Core data is mostly static: `tps6105x_voltages[]`, `tps6105x_regulator_desc`, and simple regmap-backed enable/disable/voltage ops. Dependencies/integration: consumes parent `struct tps6105x`/platform data from the MFD driver, uses parent regmap, and only registers if `pdata->mode == TPS6105X_MODE_VOLTAGE`. Risks/study notes: the voltage table includes duplicate `5V` entries matching hardware encoding; there is no DT parsing here, so board/MFD setup must already provide correct mode and regulator init data.
