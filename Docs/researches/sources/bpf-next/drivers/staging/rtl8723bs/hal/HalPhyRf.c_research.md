# Research: sources/bpf-next/drivers/staging/rtl8723bs/hal/HalPhyRf.c

Source group: `group-003346-2fe0a7e98fd5`
Grouped report: `Docs/researches/groups/group-003346-2fe0a7e98fd5_research.md`

## `sources/bpf-next/drivers/staging/rtl8723bs/hal/HalPhyRf.c`
- Purpose: generic RF calibration/power-tracking orchestration layer, delegating chip-specific details to 8723B helpers.
- Important symbols/config: `ConfigureTxpowerTrack()` just forwards to `ConfigureTxpowerTrack_8723B`; `ODM_ClearTxPowerTrackingState()` resets ODM thermal/power-tracking baselines; `ODM_TXPowerTrackingCallback_ThermalMeter()` performs averaging, delta calculation, LCK trigger, swing index updates, and finally calls chip callbacks from `struct txpwrtrack_cfg`.
- Dependencies: `odm_precomp.h`, `GET_HAL_DATA`, `PHY_QueryRFReg`, and chip callbacks populated by `ConfigureTxpowerTrack_8723B`.
- Integration role: chip-agnostic thermal tracking loop shared with chip-specific config providers.
- Risks: heavy reliance on mutable ODM state arrays and signed/unsigned index math; correctness depends on prior initialization of calibration tables and defaults; path count and swing tables come entirely from callback config.
- Study notes: this file is the runtime consumer of the static delta tables loaded from `HalHWImg8723B_RF.c`.
