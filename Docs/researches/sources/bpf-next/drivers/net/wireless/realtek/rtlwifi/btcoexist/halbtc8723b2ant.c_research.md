# Research: sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/btcoexist/halbtc8723b2ant.c

Source group: `group-002860-96f86d7d5f8e`
Grouped report: `Docs/researches/groups/group-002860-96f86d7d5f8e_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/btcoexist/halbtc8723b2ant.c`
- Purpose: RTL8723B 2-antenna Bluetooth/Wi-Fi coexistence policy engine. It translates Wi-Fi/BT runtime state into firmware H2C commands, register programming, RF settings, and power-save/TDMA/coexist-table choices.
- Important symbols/configuration:
  - Global state lives in `coex_dm` and `coex_sta`, backed by file-static `glcoex_dm_8723b_2ant` and `glcoex_sta_8723b_2ant`.
  - RSSI hysteresis helpers `btc8723b2ant_bt_rssi_state()` and `btc8723b2ant_wifi_rssi_state()` gate many decisions using threshold/tolerance logic.
  - Core policy selectors are `btc8723b2ant_action_algorithm()` and `btc8723b2ant_run_coexist_mechanism()`.
  - Firmware programming is concentrated in helpers for H2C IDs `0x60`/`0x61`/`0x62`/`0x63`/`0x64`/`0x65`/`0x66`/`0x68`/`0x69`/`0x6E`.
  - Hardware tuning relies on many fixed registers, especially coexist table `0x6c0`..`0x6cc`, BT counters `0x770/0x774`, RF reg `BTC_RF_A:0x1`, antenna control `0x948`, and statistics/reset registers like `0x76e`, `0xf16`.
- Dependencies:
  - Entire file is built around the `struct btc_coexist` callback surface from `halbt_precomp.h`: `btc_get`, `btc_set`, `btc_fill_h2c`, register read/write helpers, and nested state like `bt_link_info`, `board_info`, `stack_info`.
  - Uses kernel timing/debug primitives such as `mdelay()` and `rtl_dbg()`.
  - Consumes constants and struct layouts from the paired header, especially BT profile/status/algo enums and RSSI thresholds.
- Integration role:
  - `ex_btc8723b2ant_*` functions are the driver-facing entrypoints for lifecycle events: init, firmware preload, IPS/LPS, scan/connect/media notifications, BT info C2H handling, halt/PNP, periodic polling, and debug dump.
  - `ex_btc8723b2ant_bt_info_notify()` is the main state ingestion path from BT firmware; it updates profile/status fields then immediately reruns coexistence policy.
  - `ex_btc8723b2ant_periodical()` refreshes counters and opportunistically reruns policy when Wi-Fi status or auto-TDMA state changes.
- Risks:
  - This is heavily table- and magic-number-driven; behavior depends on undocumented register values and H2C payload formats, so small edits can silently alter RF arbitration.
  - State is global and mutable, with many “pre/current” caches used to suppress writes; missed resets can preserve stale coexistence decisions across mode changes.
  - `struct coex_dm_8723b_2ant` stores `pre_dec_bt_pwr_lvl`/`cur_dec_bt_pwr_lvl` as `bool` in the header but this C file treats them as multi-level numeric power settings, which is an obvious type-model mismatch.
  - `btc8723b2ant_sw_mechanism()` currently ignores most of its parameters and only applies low-penalty retry; callers appear to assume more software knobs exist than are actually implemented here.
  - Large decision trees such as `btc8723b2ant_ps_tdma()` and `btc8723b2ant_tdma_duration_adjust()` are hard to validate and contain repeated case mappings, making regressions easy.
- Study notes:
  - Read in this order: BT info parsing -> `btc8723b2ant_update_bt_link_info()` -> `btc8723b2ant_action_algorithm()` -> per-profile `btc8723b2ant_action_*()` functions.
  - The strongest mental model is “event-driven state machine plus cached hardware programming,” not a generic scheduler.
  - The `display_coex_info` dump is a useful map of which fields/registers the authors considered operationally important.
