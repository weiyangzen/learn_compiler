# Research: sources/bpf-next/drivers/regulator/wm8994-regulator.c

Source group: `group-003134-906e63c46c7f`
Grouped report: `Docs/researches/groups/group-003134-906e63c46c7f_research.md`

## `sources/bpf-next/drivers/regulator/wm8994-regulator.c`
- Purpose: two-LDO regulator driver for WM8994/WM8958/WM1811 codecs, with optional external enable GPIO handoff to the regulator core.
- Key symbols/config: `wm8994_ldo1_ops` is standard linear voltage control; `wm8994_ldo2_list_voltage()` is type-sensitive, especially for WM1811 where selector `0` is invalid; default consumer wiring targets `"AVDD1"` and `"DCVDD"` with default `REGULATOR_CHANGE_STATUS` constraints.
- Integration, risks, study notes: depends on WM8994 parent regmap/type, optional platform data, and optional parent-node GPIOs `"wlf,ldo1ena"`/`"wlf,ldo2ena"`; visible bug risk: `id` is computed with `ARRAY_SIZE(pdata->ldo)` before checking whether `pdata` exists, even though later logic supports missing platform data.
