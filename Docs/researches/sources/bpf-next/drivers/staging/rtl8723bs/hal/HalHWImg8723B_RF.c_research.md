# Research: sources/bpf-next/drivers/staging/rtl8723bs/hal/HalHWImg8723B_RF.c

Source group: `group-003346-2fe0a7e98fd5`
Grouped report: `Docs/researches/groups/group-003346-2fe0a7e98fd5_research.md`

## `sources/bpf-next/drivers/staging/rtl8723bs/hal/HalHWImg8723B_RF.c`
- Purpose: embeds RF/radio configuration data, Tx power tracking delta tables, and per-regulatory Tx power limit tables for 8723B.
- Important symbols/config: `Array_MP_8723B_RadioA` with conditional branches; `ODM_ReadAndConfig_MP_8723B_RadioA`; delta swing tables copied into `RFCalibrateInfo`; large string table `Array_MP_8723B_TXPWR_LMT` consumed by `odm_ConfigBB_TXPWR_LMT_8723B`.
- Dependencies: ODM config helpers and `struct odm_rf_cal_t` from `odm_precomp.h`; `memcpy`; external constants like `DELTA_SWINGIDX_SIZE`.
- Integration role: static RF bring-up and calibration-support data provider.
- Risks: the regulatory table is string-based and easy to corrupt semantically; RadioA images mix normal register pairs with branch markers in one flat array; visible file only covers RadioA, not other paths.
- Study notes: this file matters for both initial RF programming and temperature-based power tracking behavior, since it seeds the swing tables consumed later by `HalPhyRf*.c`.
