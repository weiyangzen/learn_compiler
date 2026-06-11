# Research: sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/btcoexist/halbtc8821a2ant.c

Source group: `group-002861-3472177a1c37`
Grouped report: `Docs/researches/groups/group-002861-3472177a1c37_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/btcoexist/halbtc8821a2ant.c`
- Purpose: full RTL8821A 2-antenna BT/Wi-Fi coexistence engine. It keeps per-chip decision state in static `coex_dm`/`coex_sta`, classifies RSSI/link profiles, programs firmware/HW coexistence knobs, and reacts to driver notifications.
- Important symbols/configuration: `btc8821a2ant_run_coexist_mechanism()` is the main dispatcher; `btc8821a2ant_action_algorithm()` maps BT profile combinations to `BT_8821A_2ANT_COEX_ALGO_*`; `btc8821a2ant_ps_tdma()` and `btc8821a2ant_coex_table_with_type()` encode most policy; H2C IDs `0x60`/`0x61`/`0x62`/`0x63`/`0x64`/`0x65`/`0x66`/`0x69`/`0x6e` and registers like `0x6c0..0x6cc`, `0x770/0x774`, `0xf84..0xfba` are the core tuning surface.
- Dependencies/integration: everything goes through `struct btc_coexist` callbacks from the generic coexist layer (`btc_get`, `btc_set`, `btc_fill_h2c`, register IO). The exported `ex_btc8821a2ant_*` functions are the chip-specific targets selected by the common dispatcher.
- Risks: heavy use of magic constants and duplicated switch trees makes policy drift easy; file-global static state means one shared coexist state per module instance; `ap_num` is declared but never populated in at least `btc8821a2ant_action_a2dp()` and `ex_btc8821a2ant_media_status_notify()`, making those branches effectively fixed; BT power reduction levels are treated as multi-valued integers here, but the header stores them as `bool`.
- Study notes: read in this order: notification entrypoints, `btc8821a2ant_run_coexist_mechanism()`, `btc8821a2ant_action_algorithm()`, then the action helpers and the `ps_tdma`/coex-table programming helpers.
