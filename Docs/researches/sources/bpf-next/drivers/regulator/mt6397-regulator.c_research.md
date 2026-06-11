# Research: sources/bpf-next/drivers/regulator/mt6397-regulator.c

Source group: `group-003128-f697b3977e99`
Grouped report: `Docs/researches/groups/group-003128-f697b3977e99_research.md`

## `sources/bpf-next/drivers/regulator/mt6397-regulator.c`
- Purpose: MT6397 PMIC regulator driver for several bucks, fixed rails, and table-based LDOs, with chip-revision-dependent voltage table selection and dynamic buck voltage-register selection.
- Important symbols: `struct mt6397_regulator_info` tracks status query bit, alternate buck VSEL register (`vselon_reg`), VSEL control register, and buck mode register; macros `MT6397_BUCK`, `MT6397_LDO`, `MT6397_REG_FIXED` build `mt6397_regulators[]`.
- Custom behavior: `mt6397_set_buck_vosel_reg()` checks per-buck control bits and swaps `desc.vsel_reg` to the “ON” register when hardware says that bank is active; probe reads `MT6397_CID` and switches `VGP2` to `ldo_volt_table5_v2` for revision `MT6397_REGULATOR_ID91`.
- Dependencies/integration: depends on the `mt6397` MFD parent and register headers; uses `regmap` from `struct mt6397_chip`; provides `of_map_mode` only for bucks.
- Risks: probe mutates the global static descriptor array (`desc.vsel_reg`, `desc.volt_table`), which is fine for a singleton PMIC but would be fragile if multiple instances or variant mixes were ever present; `get_status()` reads the enable register and interprets a separate query bit from the same register block.
- Study notes: the notable pattern is “descriptor patch-up before registration,” first for active VSEL bank selection and then for revision-specific voltage-table quirks.
