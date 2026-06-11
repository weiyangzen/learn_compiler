# Research: sources/bpf-next/drivers/regulator/sun20i-regulator.c

Source group: `group-003132-4d4b891def3e`
Grouped report: `Docs/researches/groups/group-003132-4d4b891def3e_research.md`

## `sources/bpf-next/drivers/regulator/sun20i-regulator.c`
- Purpose: Allwinner D1 internal system LDO driver for two rails backed by a syscon register block.
- Key symbols/config: `sun20i_d1_system_ldo_list_voltage()` customizes `regulator_list_voltage_linear()` to handle non-integral 13.333mV steps by explicit rounding; two descriptors (`ldoa`, `ldob`) share one control register with different masks; `sun20i_regulator_get_regmap()` preserves backward compatibility by trying both `syscon_node_to_regmap()` and parent `dev_get_regmap()`.
- Dependencies/integration/risk notes: platform driver selects descriptor set from `of_match` data and registers both rails using a shared regmap; integration is descriptor-driven with no enable support in this file; main study point is the custom voltage arithmetic, since any off-by-one there would misreport the hardware’s fractional step grid.
