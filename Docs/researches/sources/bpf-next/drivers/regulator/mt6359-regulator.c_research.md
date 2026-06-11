# Research: sources/bpf-next/drivers/regulator/mt6359-regulator.c

Source group: `group-003128-f697b3977e99`
Grouped report: `Docs/researches/groups/group-003128-f697b3977e99_research.md`

## `sources/bpf-next/drivers/regulator/mt6359-regulator.c`
- Purpose: MediaTek MT6359/MT6359P PMIC regulator driver. It registers a large table of bucks/LDOs/fixed rails and maps Linux regulator operations onto PMIC register fields via `regmap`.
- Important symbols: `struct mt6359_regulator_info` extends `regulator_desc` with status/mode registers; macro families `MT6359_BUCK`, `MT6359_LDO_LINEAR`, `MT6359_LDO`, `MT6359_REG_FIXED`, `MT6359P_LDO1` generate descriptor entries; `mt6359_regulators[]` and `mt6359p_regulators[]` are the variant-specific inventories.
- Mode/voltage handling: `mt6359_map_mode()` maps PMIC modes to regulator core modes; `mt6359_regulator_get_mode()`/`_set_mode()` combine FCCM/PWM and LP bits; MT6359P `VEMC` is special and uses `mt6359p_vemc_{set,get}_voltage_sel()` with TMA unlock and trap-dependent selector banks.
- Dependencies/integration: depends on the MT6397 MFD parent for `struct mt6397_chip` and shared `regmap`; register definitions come from both `mt6359` and `mt6359p` headers; probe selects the descriptor table by reading `MT6359P_HWCID`.
- Risks: mode getters return negative errors through an unsigned API; `mt6359_regulator_set_mode()` uses `curr_mode` without separately validating read failure; large macro-generated tables make variant drift easy to miss; sparse voltage tables include `0` holes, so selector/value mismatches need careful DT usage.
- Study notes: the main logic is table-driven; the only truly custom behavior is status readback, buck mode transitions, and MT6359P `VEMC` trap handling.
