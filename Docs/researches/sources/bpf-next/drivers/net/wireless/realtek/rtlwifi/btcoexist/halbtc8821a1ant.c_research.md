# Research: sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/btcoexist/halbtc8821a1ant.c

Source group: `group-002860-96f86d7d5f8e`
Grouped report: `Docs/researches/groups/group-002860-96f86d7d5f8e_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/btcoexist/halbtc8821a1ant.c`
- Purpose: RTL8821A 1-antenna coexistence implementation. Compared with 8723B 2-ant, it leans more on antenna-path steering, PS-TDMA presets, TX/RX limiting, and 5 GHz short-circuit behavior.
- Important symbols/configuration:
  - File-static `coex_dm`/`coex_sta` hold persistent policy and observed state.
  - RSSI helpers `btc8821a1ant_bt_rssi_state()` and `btc8821a1ant_wifi_rssi_state()` again provide hysteretic thresholding.
  - TX shaping helpers `btc8821a1ant_update_ra_mask()`, `btc8821a1ant_auto_rate_fb_retry()`, `btc8821a1ant_retry_limit()`, and `btc8821a1ant_ampdu_max_time()` directly reprogram Wi-Fi retry/rate behavior.
  - `btc8821a1ant_ps_tdma()` is the central preset dispatcher; it maps many numeric “type” codes to H2C `0x60` payloads and antenna path choices.
  - `btc8821a1ant_set_ant_path()` is especially important in 1-ant mode, controlling PTA/Wi-Fi/BT ownership via registers like `0x4c`, `0xcb4`, `0xcb7`, and `0x765`.
- Dependencies:
  - Same `btc_coexist` abstraction layer as the 8723B file: state queries, actions, H2C filling, and register access all go through callbacks.
  - Relies on header-defined enums and bitfields for BT profile/status interpretation.
  - Uses debug output heavily; `display_coex_info` also reads many hardware/debug registers directly.
- Integration role:
  - `ex_btc8821a1ant_*` event handlers plug into the generic coexistence framework for init, power transitions, scan/connect/media/special-packet events, BT C2H info, halt/PNP, and periodic servicing.
  - `ex_btc8821a1ant_bt_info_notify()` is again the main BT-to-policy bridge, parsing profile bits, retry count, RSSI, ext flags, and then rerunning coexistence.
  - `btc8821a1ant_run_coexist_mechanism()` is the main coordinator: it handles manual/stop/IPS/5G exit paths, multi-port logic, TX/RX limitation setup, software coexistence hints, and then full TDMA/table selection.
- Risks:
  - The implementation mixes “software coexistence” and “non-software coexistence” phases, so behavior is distributed across multiple passes and can be hard to reason about after changes.
  - PS-TDMA type numbers are opaque and numerous; correctness depends on preserving exact byte sequences and side effects like RSSI adjustment values.
  - There are several state short-circuits (`manual_control`, `stop_coex_dm`, `bt_disabled`, `wifi_under_5g`) that can leave hardware in different ownership modes depending on call order.
  - The condition `((bt_rssi_state != BTC_RSSI_STATE_HIGH) && (bt_rssi_state == BTC_RSSI_STATE_STAY_HIGH))` in `btc8821a1ant_act_wifi_con_bt_acl_busy()` is unsatisfiable, so that branch is effectively dead.
  - `ex_btc8821a1ant_periodical()` mostly increments counters and queries BT info; unlike the 8723B code it does not actively rerun policy from periodic sampling, so behavior depends more on event notifications.
- Study notes:
  - A useful reading path is: header enums/structs -> `bt_info_notify` parser -> `run_coexist_mechanism` -> `action_wifi_*` and `act_wifi_*` helpers -> `ps_tdma`.
  - The main conceptual difference from 2-ant is that 1-ant policy must explicitly arbitrate antenna ownership and tune Wi-Fi retry/aggregation more aggressively.
