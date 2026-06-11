# Research: sources/bpf-next/drivers/regulator/mt6331-regulator.c

Source group: `group-003127-87b8321f3f3f`
Grouped report: `Docs/researches/groups/group-003127-87b8321f3f3f_research.md`

## `sources/bpf-next/drivers/regulator/mt6331-regulator.c`
- Purpose: MediaTek MT6331 platform regulator driver with several DVFS bucks plus a large set of table/fixed/AO LDOs, derived from the MT6323 style but with extra status-register handling for some rails.
- Important symbols/config: `struct mt6331_regulator_info` adds `status_reg/status_mask` for rails without a query-enable bit; macros differentiate AO LDOs, standard LDOs, and special `LDO_S` regulators; `mt6331_set_buck_vosel_reg()` chooses active BUCK VSEL banks based on control bits.
- Dependencies/integration: sits on MT6397 MFD regmap and registers all regulators after validating chip revision. Revision `0x10` is explicitly rejected because VSEL interpretation differs and could overvolt hardware.
- Risks/study notes: `status_reg/status_mask` fields are only useful if the chosen ops actually expose status. The `mt6331_volt_table_no_qi_ops` used by `LDO_S` regulators omit `get_status`, so those extra status fields are not consumed through the regulator API here. As with MT6323, BUCK descriptors are mutated at probe.
