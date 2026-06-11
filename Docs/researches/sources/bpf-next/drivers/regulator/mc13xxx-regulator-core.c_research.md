# Research: sources/bpf-next/drivers/regulator/mc13xxx-regulator-core.c

Source group: `group-003127-87b8321f3f3f`
Grouped report: `Docs/researches/groups/group-003127-87b8321f3f3f_research.md`

## `sources/bpf-next/drivers/regulator/mc13xxx-regulator-core.c`
- Purpose: shared regulator-core helpers for MC13xxx-family PMIC drivers, providing generic enable/disable/selector ops, fixed-voltage validation, and OF regulator parsing.
- Important symbols/config: `mc13xxx_regulator_enable/disable/is_enabled`, `mc13xxx_regulator_set_voltage_sel`, and `mc13xxx_regulator_get_voltage` are the common implementation used by family-specific descriptor tables; DT helpers are `mc13xxx_get_num_regulators_dt()` and `mc13xxx_parse_regulators_dt()`.
- Dependencies/integration: depends on the MFD-level `mc13xxx_reg_read/reg_rmw`, plus regulator OF helpers; family drivers provide `struct mc13xxx_regulator` tables and plug these ops into descriptors built with `mc13xxx.h`.
- Risks/study notes: `mc13xxx_regulator_get_voltage()` uses `BUG_ON(val >= n_voltages)`, so malformed tables or register contents can turn into a hard failure rather than graceful error handling. DT parsing updates `priv->num_regulators` to the parsed count, so later loops rely on that side effect.
