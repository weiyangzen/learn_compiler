# Research: sources/bpf-next/drivers/regulator/mt6357-regulator.c

Source group: `group-003127-87b8321f3f3f`
Grouped report: `Docs/researches/groups/group-003127-87b8321f3f3f_research.md`

## `sources/bpf-next/drivers/regulator/mt6357-regulator.c`
- Purpose: MediaTek MT6357 regulator driver for a modern MT6397-family PMIC, exposing bucks, selector-table LDOs, linear VSRAM LDOs, and fixed rails.
- Important symbols/config: `struct mt6357_regulator_info` stores “DA” monitor registers for true voltage readback; macros `MT6357_BUCK`, `MT6357_LDO`, `MT6357_LDO1`, and `MT6357_REG_FIXED` build descriptors; large selector tables encode sparse analog settings for many LDOs.
- Dependencies/integration: runs as a platform child of the MT6397 MFD, inherits the parent OF node with `device_set_of_node_from_dev()`, and uses generic regulator-regmap ops plus the custom `mt6357_get_buck_voltage_sel()` for monitor-backed readout.
- Risks/study notes: LDO voltage tables contain many zeros, meaning selector space is sparse and only `map_voltage_iterate`/table-based lookup is safe. The driver registers every regulator unconditionally and assumes the DA monitor registers mirror effective selector state for BUCKs and linear VSRAM rails.
