# Research: sources/bpf-next/drivers/regulator/hi6421v600-regulator.c

Source group: `group-003125-7b0f05bc91fd`
Grouped report: `Docs/researches/groups/group-003125-7b0f05bc91fd_research.md`

## `sources/bpf-next/drivers/regulator/hi6421v600-regulator.c`
SPMI-based Hi6421v600 driver for eight known LDO rails. The main data model is `hi6421_spmi_reg_info` with voltage tables, ECO masks, and load thresholds; `hi6421_spmi_regulator_enable()` serializes enables with a mutex and enforces an `off_on_delay` sleep after enabling to avoid simultaneous startup stress. It depends on a parent SPMI core exposing a regmap in `dev_get_drvdata()`, and reuses generic regmap voltage/mode helpers for most behavior. Risks: mode getters ignore `regmap_read()` failures, the probe assumes the parent stored a bare `regmap *` as drvdata, and `vsel_mask = ARRAY_SIZE(vtable) - 1` only works because each table length is a power-of-two-like selector width.
