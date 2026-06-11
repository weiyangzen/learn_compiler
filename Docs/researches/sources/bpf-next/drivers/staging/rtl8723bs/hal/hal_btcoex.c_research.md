# Research: sources/bpf-next/drivers/staging/rtl8723bs/hal/hal_btcoex.c

Source group: `group-003346-2fe0a7e98fd5`
Grouped report: `Docs/researches/groups/group-003346-2fe0a7e98fd5_research.md`

## `sources/bpf-next/drivers/staging/rtl8723bs/hal/hal_btcoex.c`
- Purpose: adapter glue and runtime dispatcher for Bluetooth coexistence. It owns global `GLBtCoexist`, exposes driver-facing `hal_btcoex_*` APIs, fills callback function pointers, and translates driver state into coexistence notifications.
- Important symbols/config: `hal_btcoex_Initialize()` wires all `fBtc*` callbacks; `halbtcoutsrc_Get`/`Set` implement the coexistence framework RPC surface; global scan/IQK flags `GLBtcWiFiInScanState`/`GLBtcWiFiInIQKState`; notification wrappers `EXhalbtcoutsrc_*`; BT register write path uses H2C `0x67`.
- Dependencies: `hal_data.h`, `hal_btcoex.h`, `Mp_Precomp.h`, many driver services (`rtw_btcoex_*`, `rtw_hal_fill_h2c_cmd`, `PHY_*`, MLME state helpers).
- Integration role: this is the bridge between generic driver state and chip/antenna-specific coexistence engines (`EXhalbtc8723b2ant_*` or `EXhalbtc8723b1ant_*`).
- Risks: global singleton design means one bound adapter only; `halbtcoutsrc_Get/Set` use `void *` payload typing like the framework header; some getters return stubbed `false`/zero for unsupported features; BT register read is unimplemented; notification ordering and low-power interactions are subtle.
- Study notes: read `hal_btcoex_Initialize` first, then `halbtcoutsrc_Get/Set`, then the public `hal_btcoex_*` wrappers to see how the rest of the driver enters the coexistence subsystem.
