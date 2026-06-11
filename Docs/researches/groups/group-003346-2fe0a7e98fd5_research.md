## `sources/bpf-next/drivers/staging/rtl8723bs/hal/HalBtc8723b2Ant.c`
- Purpose: full 8723B two-antenna Bluetooth/Wi-Fi coexistence policy engine. It translates Wi-Fi/BT state into register writes, H2C firmware commands, antenna routing, PS-TDMA slots, power backoff, AGC/DAC tuning, and coexistence tables.
- Important symbols/config: global singleton state `GLCoexDm8723b2Ant`/`GLCoexSta8723b2Ant`; RSSI hysteresis helpers `halbtc8723b2ant_BtRssiState` and `halbtc8723b2ant_WifiRssiState`; profile classifier `halbtc8723b2ant_ActionAlgorithm`; core action dispatcher `halbtc8723b2ant_RunCoexistMechanism`; many hard-coded H2C IDs (`0x60`..`0x6E`) and register addresses (`0x948`, `0x764`, `0x6c0`..`0x6cc`, RF `0x1e`, etc.).
- Dependencies: uses `struct btc_coexist` callbacks from `HalBtcOutSrc.h` for all hardware access (`fBtcGet/Set`, RF/BB/MAC I/O, BT reg writes, H2C). State enums/macros come from `HalBtc8723b2Ant.h` and `HalBtcOutSrc.h`.
- Integration role: this is the chip/antenna-specific implementation behind exported `EXhalbtc8723b2ant_*` entry points. `hal_btcoex.c` binds adapter services into `btc_coexist`, then routes lifecycle notifications here.
- Risks: behavior is largely table-driven by magic numbers with minimal comments; many branches depend on global mutable state and implicit firmware semantics; `halbtc8723b2ant_TdmaDurationAdjust` is especially stateful and hard to reason about; scan/link/roam exceptions can temporarily desync `curPsTdma` vs `psTdmaDuAdjType`; no locking is visible around globals.
- Study notes: read this in layers: exported notify functions -> `halbtc8723b2ant_RunCoexistMechanism` -> `ActionAlgorithm` -> per-profile `Action*` handlers -> low-level setters (`PsTdma`, `CoexTable`, `DecBtPwr`, `FwDacSwingLvl`, `SetAntPath`).

## `sources/bpf-next/drivers/staging/rtl8723bs/hal/HalBtc8723b2Ant.h`
- Purpose: declares the 8723B 2-antenna coexistence interface, profile/status enums, BT info bit definitions, and per-chip coexistence state structs.
- Important symbols/config: BT info bit masks (`BT_INFO_8723B_2ANT_B_*`), RSSI tolerance `BTC_RSSI_COEX_THRESH_TOL_8723B_2ANT`, coexistence algorithm enums (`BT_8723B_2ANT_COEX_ALGO_*`), DM/state carriers `struct coex_dm_8723b_2ant` and `struct coex_sta_8723b_2ant`.
- Dependencies: depends on `struct btc_coexist` from `HalBtcOutSrc.h`; function prototypes are consumed by `hal_btcoex.c` and implemented in `HalBtc8723b2Ant.c`.
- Integration role: this is the ABI between generic coexistence dispatch and the 8723B 2-antenna policy implementation.
- Risks: structs are state-heavy and tightly coupled to implementation order; many fields are firmware/register shadow copies with no encapsulation; enum values are part of control flow and should stay stable.
- Study notes: `coex_dm_8723b_2ant` tracks commanded settings and hysteresis, while `coex_sta_8723b_2ant` tracks observed BT/Wi-Fi state.

## `sources/bpf-next/drivers/staging/rtl8723bs/hal/HalBtcOutSrc.h`
- Purpose: generic coexistence framework header. It defines callback types, cross-layer get/set IDs, shared board/link/state structs, and the main `struct btc_coexist`.
- Important symbols/config: execution flags `NORMAL_EXEC`/`FORCE_EXEC`; antenna placement constants; `BTC_GET_*` and `BTC_SET_*` enums used as the coexistence control API; callback typedefs for BB/RF/MAC/H2C/BT register access; `struct btc_coexist` function table and persistent state.
- Dependencies: consumed by both coexistence policy code (`HalBtc8723b2Ant.c`) and adapter glue (`hal_btcoex.c`); also references external types like `enum rt_media_status`.
- Integration role: central interface boundary between chip-specific coexistence logic and the rest of the driver.
- Risks: enum-based RPC style is brittle and not type-safe; many operations depend on caller/callee agreeing on payload type in `void *`; `GLBtCoexist` is global shared state.
- Study notes: understand `BTC_GET_*`/`BTC_SET_*` first; almost every coexistence decision path is expressed through those IDs.

## `sources/bpf-next/drivers/staging/rtl8723bs/hal/HalHWImg8723B_BB.c`
- Purpose: embeds baseband initialization images for 8723B: AGC table, PHY register table, and PHY page/register overrides.
- Important symbols/config: `CheckPositive()` gates conditional config blocks against ODM board/cut/package/interface metadata; arrays `Array_MP_8723B_AGC_TAB`, `Array_MP_8723B_PHY_REG`, `Array_MP_8723B_PHY_REG_PG`; loaders `ODM_ReadAndConfig_MP_8723B_*`.
- Dependencies: uses ODM helpers/macros from `odm_precomp.h`, including `odm_ConfigBB_*`, `READ_NEXT_PAIR`, `COND_ELSE`, `COND_ENDIF`, `ARRAY_SIZE`.
- Integration role: this is static hardware bring-up data consumed by ODM/PHY initialization, not runtime logic.
- Risks: register images are opaque magic data; conditional parser correctness depends on external macros; mismatched array contents can silently misprogram hardware.
- Study notes: the arrays are the real payload; the loader loops are generic parsers reused across multiple image files.

## `sources/bpf-next/drivers/staging/rtl8723bs/hal/HalHWImg8723B_BB.h`
- Purpose: prototypes BB image loader entry points.
- Important symbols/config: `ODM_ReadAndConfig_MP_8723B_AGC_TAB`, `...PHY_REG`, `...PHY_REG_PG`, plus declared `ODM_GetVersion_MP_8723B_PHY_REG_PG`.
- Dependencies: requires `struct dm_odm_t`; implemented by `HalHWImg8723B_BB.c` except the visible prompt does not show `ODM_GetVersion_MP_8723B_PHY_REG_PG`.
- Integration role: public declaration surface for ODM init code.
- Risks: visible header/implementation mismatch for the version getter suggests either an omitted implementation elsewhere or dead declaration.
- Study notes: this file is thin; the meaningful content is in the corresponding `.c` arrays.

## `sources/bpf-next/drivers/staging/rtl8723bs/hal/HalHWImg8723B_MAC.c`
- Purpose: embeds and applies the 8723B MAC register initialization image.
- Important symbols/config: `Array_MP_8723B_MAC_REG`; same `CheckPositive()` conditional matching logic as BB/RF image loaders; `ODM_ReadAndConfig_MP_8723B_MAC_REG`.
- Dependencies: ODM parser/config helpers from `odm_precomp.h`, especially `odm_ConfigMAC_8723B`.
- Integration role: one-time MAC programming during hardware init.
- Risks: all hardware semantics are hard-coded register bytes; conditional branch parser shares the same fragility as the BB image loaders.
- Study notes: compared with the BB file, this one is simpler because it only carries one image table.

## `sources/bpf-next/drivers/staging/rtl8723bs/hal/HalHWImg8723B_MAC.h`
- Purpose: declares the MAC image loader.
- Important symbols/config: single exported function `ODM_ReadAndConfig_MP_8723B_MAC_REG`.
- Dependencies: requires `struct dm_odm_t`; implemented in `HalHWImg8723B_MAC.c`.
- Integration role: header-only glue for ODM/hardware init callers.
- Risks: none beyond normal prototype drift.
- Study notes: minimal wrapper; no standalone logic.

## `sources/bpf-next/drivers/staging/rtl8723bs/hal/HalHWImg8723B_RF.c`
- Purpose: embeds RF/radio configuration data, Tx power tracking delta tables, and per-regulatory Tx power limit tables for 8723B.
- Important symbols/config: `Array_MP_8723B_RadioA` with conditional branches; `ODM_ReadAndConfig_MP_8723B_RadioA`; delta swing tables copied into `RFCalibrateInfo`; large string table `Array_MP_8723B_TXPWR_LMT` consumed by `odm_ConfigBB_TXPWR_LMT_8723B`.
- Dependencies: ODM config helpers and `struct odm_rf_cal_t` from `odm_precomp.h`; `memcpy`; external constants like `DELTA_SWINGIDX_SIZE`.
- Integration role: static RF bring-up and calibration-support data provider.
- Risks: the regulatory table is string-based and easy to corrupt semantically; RadioA images mix normal register pairs with branch markers in one flat array; visible file only covers RadioA, not other paths.
- Study notes: this file matters for both initial RF programming and temperature-based power tracking behavior, since it seeds the swing tables consumed later by `HalPhyRf*.c`.

## `sources/bpf-next/drivers/staging/rtl8723bs/hal/HalHWImg8723B_RF.h`
- Purpose: declares RF image/power-table loader entry points.
- Important symbols/config: `ODM_ReadAndConfig_MP_8723B_RadioA`, `...TxPowerTrack_SDIO`, `...TXPWR_LMT`, plus declared version getters.
- Dependencies: requires `struct dm_odm_t`; corresponding visible `.c` implements loaders but not the shown version getter bodies.
- Integration role: public RF image API for PHY/ODM init.
- Risks: same potential declaration/implementation drift as the BB header.
- Study notes: the presence of SDIO-specific power-track loader matches this repository’s SDIO-oriented 8723bs driver.

## `sources/bpf-next/drivers/staging/rtl8723bs/hal/HalPhyRf.c`
- Purpose: generic RF calibration/power-tracking orchestration layer, delegating chip-specific details to 8723B helpers.
- Important symbols/config: `ConfigureTxpowerTrack()` just forwards to `ConfigureTxpowerTrack_8723B`; `ODM_ClearTxPowerTrackingState()` resets ODM thermal/power-tracking baselines; `ODM_TXPowerTrackingCallback_ThermalMeter()` performs averaging, delta calculation, LCK trigger, swing index updates, and finally calls chip callbacks from `struct txpwrtrack_cfg`.
- Dependencies: `odm_precomp.h`, `GET_HAL_DATA`, `PHY_QueryRFReg`, and chip callbacks populated by `ConfigureTxpowerTrack_8723B`.
- Integration role: chip-agnostic thermal tracking loop shared with chip-specific config providers.
- Risks: heavy reliance on mutable ODM state arrays and signed/unsigned index math; correctness depends on prior initialization of calibration tables and defaults; path count and swing tables come entirely from callback config.
- Study notes: this file is the runtime consumer of the static delta tables loaded from `HalHWImg8723B_RF.c`.

## `sources/bpf-next/drivers/staging/rtl8723bs/hal/HalPhyRf.h`
- Purpose: generic RF calibration header.
- Important symbols/config: `enum pwrtrack_method` (`BBSWING`, `TXAGC`, `MIX_MODE`); callback typedefs for setting power, running LCK, and selecting swing tables; `struct txpwrtrack_cfg`; prototypes for the generic thermal tracking functions.
- Dependencies: used by both `HalPhyRf.c` and chip-specific `HalPhyRf_8723B.c`.
- Integration role: defines the callback contract between generic power tracking logic and chip-specific implementations.
- Risks: callback contract is concise but implicit; callers must fully populate `txpwrtrack_cfg`.
- Study notes: read this before `HalPhyRf.c` and `HalPhyRf_8723B.c` to understand the division of responsibility.

## `sources/bpf-next/drivers/staging/rtl8723bs/hal/HalPhyRf_8723B.c`
- Purpose: 8723B-specific RF calibration implementation: Tx power tracking, IQK, LCK, IQ compensation save/restore, and antenna-path-sensitive IQK flows.
- Important symbols/config: `ConfigureTxpowerTrack_8723B`; `ODM_TxPwrTrackSetPwr_8723B`; `GetDeltaSwingTable_8723B`; large IQK pipeline through `PHY_IQCalibrate_8723B`, `phy_IQCalibrate_8723B`, `phy_PathA/B_*IQK*`, similarity comparison, and matrix fill helpers; extensive use of fixed BB/RF registers (`0x948`, `0x764`, `rTx_IQK`, `rOFDM0_*`, RF `0xed`, `0x43`, etc.).
- Dependencies: `drv_types.h`, `odm_precomp.h`, ODM calibration structs, PHY/RTW register I/O helpers, RF/BB register constants, swing tables such as `OFDMSwingTable_New` and `CCKSwingTable_*`.
- Integration role: this is the chip backend used by `HalPhyRf.c` and presumably invoked during PHY init/recalibration and coexistence-sensitive tuning.
- Risks: highly hardware-specific sequences with delays and magic thresholds; many operations temporarily force `GNT_BT`/antenna paths, so coexistence interaction is delicate; restore paths are complex and stateful; several static helpers have names similar but not identical to declarations in the header.
- Study notes: split study into two halves: temperature power tracking (`ConfigureTxpowerTrack_8723B`, `ODM_TxPwrTrackSetPwr_8723B`) and IQK/LCK calibration (`PHY_IQCalibrate_8723B`, `PHY_LCCalibrate_8723B`).

## `sources/bpf-next/drivers/staging/rtl8723bs/hal/HalPhyRf_8723B.h`
- Purpose: declares 8723B RF calibration constants and chip-specific entry points.
- Important symbols/config: timing/count constants (`IQK_DELAY_TIME_8723B`, `AVG_THERMAL_NUM_8723B`, `RF_T_METER_8723B`); prototypes for Tx power track config, IQK/LCK, and some internal helper-like names.
- Dependencies: paired with `HalPhyRf_8723B.c`; uses generic `txpwrtrack_cfg` and adapter/ODM types.
- Integration role: chip-specific public header consumed by generic RF code and probably PHY init code.
- Risks: visible declarations like `_PHY_SaveADDARegisters_8723B` differ in naming from visible static definitions (`_PHY_SaveADDARegisters8723B`), so not every declaration obviously maps to a visible exported symbol here.
- Study notes: treat this as an index of calibration capabilities rather than a complete API guarantee.

## `sources/bpf-next/drivers/staging/rtl8723bs/hal/HalPwrSeqCmd.c`
- Purpose: generic power-sequence command interpreter for Realtek WLAN power-up/down scripts.
- Important symbols/config: `HalPwrSeqCmdParsing()` processes `struct wlan_pwr_cfg` entries until `PWR_CMD_END`; supports `READ`, `WRITE`, `POLLING`, `DELAY`; honors cut/fab/interface masks; special-cases SDIO local register accesses via CMD52 helpers.
- Dependencies: `drv_types.h`, `HalPwrSeqCmd.h`, `rtw_read8`/`rtw_write8`, `SdioLocalCmd52Read1Byte`/`Write1Byte`, and `GET_PWR_CFG_*` macros.
- Integration role: reusable executor for declarative power-sequence arrays, likely used during chip power state transitions.
- Risks: polling uses a fixed `maxPollingCnt` and 10us backoff; failure just returns `false`; parser assumes well-formed terminated arrays and loops forever otherwise.
- Study notes: this file is logic-heavy but conceptually simple; the complexity lives in external power-sequence tables, not shown here.

## `sources/bpf-next/drivers/staging/rtl8723bs/hal/Mp_Precomp.h`
- Purpose: small aggregation header for coexistence-related compilation units.
- Important symbols/config: includes `drv_types.h`, `hal_data.h`, `HalBtcOutSrc.h`, both 1-ant and 2-ant coexistence headers; defines `BT_TMP_BUF_SIZE`; undefines `bEnable` if present.
- Dependencies: used by `HalBtc8723b2Ant.c` and `hal_btcoex.c`.
- Integration role: convenience/precompiled-header style include point for BT coexistence code.
- Risks: broad include aggregation increases coupling; `#undef bEnable` hints at macro namespace conflict management.
- Study notes: this file tells you the coexistence subsystem is built around a shared generic layer plus antenna-count-specific implementations.

## `sources/bpf-next/drivers/staging/rtl8723bs/hal/hal_btcoex.c`
- Purpose: adapter glue and runtime dispatcher for Bluetooth coexistence. It owns global `GLBtCoexist`, exposes driver-facing `hal_btcoex_*` APIs, fills callback function pointers, and translates driver state into coexistence notifications.
- Important symbols/config: `hal_btcoex_Initialize()` wires all `fBtc*` callbacks; `halbtcoutsrc_Get`/`Set` implement the coexistence framework RPC surface; global scan/IQK flags `GLBtcWiFiInScanState`/`GLBtcWiFiInIQKState`; notification wrappers `EXhalbtcoutsrc_*`; BT register write path uses H2C `0x67`.
- Dependencies: `hal_data.h`, `hal_btcoex.h`, `Mp_Precomp.h`, many driver services (`rtw_btcoex_*`, `rtw_hal_fill_h2c_cmd`, `PHY_*`, MLME state helpers).
- Integration role: this is the bridge between generic driver state and chip/antenna-specific coexistence engines (`EXhalbtc8723b2ant_*` or `EXhalbtc8723b1ant_*`).
- Risks: global singleton design means one bound adapter only; `halbtcoutsrc_Get/Set` use `void *` payload typing like the framework header; some getters return stubbed `false`/zero for unsupported features; BT register read is unimplemented; notification ordering and low-power interactions are subtle.
- Study notes: read `hal_btcoex_Initialize` first, then `halbtcoutsrc_Get/Set`, then the public `hal_btcoex_*` wrappers to see how the rest of the driver enters the coexistence subsystem.
