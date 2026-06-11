# Research: sources/bpf-next/drivers/regulator/max77541-regulator.c

Source group: `group-003126-c283ff49b647`
Grouped report: `Docs/researches/groups/group-003126-c283ff49b647_research.md`

## `sources/bpf-next/drivers/regulator/max77541-regulator.c`
- Purpose: platform regulator driver for MAX77540/MAX77541, exposing two bucks with pickable voltage range banks.
- Important symbols/config: `max77540_buck_ranges[]` and `max77541_buck_ranges[]` encode different voltage tables; `linear_range_selectors_bitfield = max77541_buck_volt_range_sel` ties selector-bank choice to `MAX77541_REG_Mx_CFG1`; `max77541->id` from parent MFD chooses which descriptor array to use.
- Dependencies/integration: depends entirely on parent `struct max77541` and register definitions from `<linux/mfd/max77541.h>`; registers two platform regulators on a child device named `max77540-regulator` or `max77541-regulator`.
- Risks/study notes: no custom DT parsing or runtime validation beyond parent ID; configuration is fully delegated to generic pickable-regmap helpers, so correctness hinges on the MFD register definitions and range arrays matching silicon exactly.
