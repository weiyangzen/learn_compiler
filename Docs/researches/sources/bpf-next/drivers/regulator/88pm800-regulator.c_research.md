# Research: sources/bpf-next/drivers/regulator/88pm800-regulator.c

Source group: `group-003120-21dd095f94c5`
Grouped report: `Docs/researches/groups/group-003120-21dd095f94c5_research.md`

## `sources/bpf-next/drivers/regulator/88pm800-regulator.c`
- Purpose: platform regulator driver for Marvell 88PM800 PMIC, registering 5 bucks and 19 LDOs with mixed linear-range and table-based voltage selection.
- Important symbols: `struct pm800_regulator_info`, macro generators `PM800_BUCK`/`PM800_LDO`, voltage tables/ranges, and `pm800_regulator_probe()`.
- Dependencies: regulator core, `mfd/88pm80x.h`, parent `pm80x_chip`/platform data, and regmap supplied by the MFD power subchip.
- Integration role: consumes MFD-provided register access and optional platform init data, then exposes PMIC rails through the regulator framework.
- Risks: probe validates `pdata->num_regulators` against the count of non-NULL slots in `pdata->regulators`, but otherwise assumes the array shape matches `PM800_ID_*`; some DVC-capable registers exist in the constants but this file only models ordinary regulator operations.
- Study notes: the macro expansion is worth reading carefully because it encodes descriptor naming, OF matching, register selection, and enable bits in one place.
