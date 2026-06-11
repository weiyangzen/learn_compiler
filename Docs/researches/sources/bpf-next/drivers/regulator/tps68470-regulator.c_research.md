# Research: sources/bpf-next/drivers/regulator/tps68470-regulator.c

Source group: `group-003134-906e63c46c7f`
Grouped report: `Docs/researches/groups/group-003134-906e63c46c7f_research.md`

## `sources/bpf-next/drivers/regulator/tps68470-regulator.c`
- Purpose: exposes TPS68470 PMIC rails (`CORE`, `ANA`, `VCM`, `VIO`, `VSIO`, `AUX1`, `AUX2`) through the regulator framework, with a special clock dependency for the core buck.
- Key symbols/config: `tps68470_regulator_enable()` and `_disable()` wrap regmap enable/disable and manage `tps68470-clk` for `TPS68470_CORE`; voltage encoding uses `tps68470_ldo_ranges[]` and `tps68470_core_ranges[]`; `VIO` uses `tps68470_always_on_reg_ops` and has no software enable path.
- Integration, risks, study notes: depends on parent regmap from the MFD driver, platform data `tps68470_regulator_platform_data`, and a named clock; `subsys_initcall()` is used to win ACPI probe ordering for camera sensor dependencies; visible risk is state skew if `clk_disable_unprepare()` succeeds but `regulator_disable_regmap()` fails for `CORE`.
