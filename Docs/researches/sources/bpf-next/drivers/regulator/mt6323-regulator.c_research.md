# Research: sources/bpf-next/drivers/regulator/mt6323-regulator.c

Source group: `group-003127-87b8321f3f3f`
Grouped report: `Docs/researches/groups/group-003127-87b8321f3f3f_research.md`

## `sources/bpf-next/drivers/regulator/mt6323-regulator.c`
- Purpose: MediaTek MT6323 platform regulator driver, registering a large mixed set of bucks, fixed LDOs, table-based LDOs, and standby-capable LDOs on top of the MT6397 MFD regmap.
- Important symbols/config: `struct mt6323_regulator_info` tracks per-regulator status, alternate VSEL-on registers, and optional low-power mode bits; `MT6323_BUCK`, `MT6323_LDO`, and `MT6323_REG_FIXED` build the descriptor table; `mt6323_set_buck_vosel_reg()` switches BUCK VSEL source depending on hardware-control state.
- Dependencies/integration: depends on MT6397 core and MT6323 register headers; probe first resolves active BUCK voltage registers, reads chip ID, then registers every entry in `mt6323_regulators[]`.
- Risks/study notes: this driver mutates global descriptor state (`desc.vsel_reg`) at probe time to match live hardware control mode. Many LDOs expose standby mode via separate mode bits; some fixed regulators carry mode ops but deliberately reject them when `modeset_mask` is zero.
