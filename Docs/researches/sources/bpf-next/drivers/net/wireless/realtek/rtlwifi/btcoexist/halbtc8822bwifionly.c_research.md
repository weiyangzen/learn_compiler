# Research: sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/btcoexist/halbtc8822bwifionly.c

Source group: `group-002861-3472177a1c37`
Grouped report: `Docs/researches/groups/group-002861-3472177a1c37_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/btcoexist/halbtc8822bwifionly.c`
- Purpose: minimal “Wi-Fi only” hardware configuration path for RTL8822B, mainly antenna mux and grant-signal programming when BT coexistence logic is not active.
- Important symbols/configuration: `ex_hal8822b_wifi_only_hw_config()` programs BB registers `0x4c`, `0xcb4`, `0x974`, `0x1990`, `0xcbc`, `0x70`, `0x1704`, `0x1700`; `hal8822b_wifi_only_switch_antenna()` toggles `0xcbc[9:8]` based on `is_5g`.
- Dependencies/integration: depends on `halwifionly_phy_set_bb_reg()` from the shared coexist header and is intended to be called via generic wifi-only wrapper hooks.
- Risks: policy is extremely thin and entirely register-driven; correctness depends on callers invoking it at band/scan transitions, but the generic wrapper shown in this prompt does not wire these calls through.
- Study notes: pair this with `halbtcoutsrc.c`; the latter currently contains empty wifi-only dispatcher bodies.
