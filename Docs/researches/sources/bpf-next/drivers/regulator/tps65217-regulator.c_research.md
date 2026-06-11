# Research: sources/bpf-next/drivers/regulator/tps65217-regulator.c

Source group: `group-003133-cc117772833c`
Grouped report: `Docs/researches/groups/group-003133-cc117772833c_research.md`

## `sources/bpf-next/drivers/regulator/tps65217-regulator.c`
Purpose: TPS65217 PMIC regulator block driver with protected-register writes, GO-bit-triggered DCDC transitions, and suspend strobe control via bypass registers. Important symbols are `TPS65217_REGULATOR(...)`, `tps65217_pmic_set_voltage_sel()`, `tps65217_pmic_set_suspend_enable/disable()`, voltage tables/ranges for DCDC/LDO rails, and `tps->strobes[]` populated from hardware defaults at probe. Dependencies/integration: platform child of TPS65217 MFD, regmap-like accessor helpers from the parent (`tps65217_set_bits`, `reg_read`), board init data, regulator core. Risks/study notes: suspend-disable depends on stored default strobe masks; LDO3/LDO4 enable masks combine multiple bits, so these rails are modeled as compound controls rather than simple enables.
