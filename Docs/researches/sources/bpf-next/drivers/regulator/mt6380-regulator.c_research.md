# Research: sources/bpf-next/drivers/regulator/mt6380-regulator.c

Source group: `group-003128-f697b3977e99`
Grouped report: `Docs/researches/groups/group-003128-f697b3977e99_research.md`

## `sources/bpf-next/drivers/regulator/mt6380-regulator.c`
- Purpose: MT6380 PMIC regulator driver for three bucks and five LDO/fixed rails, exposing voltage selection and simple AUTO/PWM mode switching.
- Important symbols: `struct mt6380_regulator_info` adds `vselon_reg` and mode register metadata around `regulator_desc`; macro families `MT6380_BUCK`, `MT6380_LDO`, `MT6380_REG_FIXED` populate `mt6380_regulators[]`.
- Voltage/mode model: bucks use `linear_range` tables, LDOs use small voltage tables, fixed rails use one voltage; `mt6380_regulator_set_mode()`/`_get_mode()` only support `REGULATOR_MODE_NORMAL` and `REGULATOR_MODE_FAST`.
- Dependencies/integration: gets a parent `regmap` via `dev_get_regmap()`, registers each descriptor directly, and binds through both platform IDs and OF compatible `"mediatek,mt6380-regulator"`.
- Risks: `vselon_reg` is stored but unused in this file, suggesting missing or future hardware-control support; descriptors do not provide `of_map_mode`, so DT mode properties parsed by generic OF helpers cannot be translated here.
- Study notes: mostly a straightforward table-driven driver; the long register define block is wider than the subset actually consumed by regulator registration.
