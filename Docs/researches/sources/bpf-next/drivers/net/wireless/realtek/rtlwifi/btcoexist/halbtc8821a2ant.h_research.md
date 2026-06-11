# Research: sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/btcoexist/halbtc8821a2ant.h

Source group: `group-002861-3472177a1c37`
Grouped report: `Docs/researches/groups/group-002861-3472177a1c37_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/btcoexist/halbtc8821a2ant.h`
- Purpose: definition file for the RTL8821A 2-antenna coexist implementation.
- Important symbols/configuration: BT info bit masks (`BT_INFO_8821A_2ANT_B_*`), hysteresis thresholds (`BTC_RSSI_COEX_THRESH_TOL_8821A_2ANT`, Wi-Fi `42`, BT `46`), status/algorithm enums, and the persistent state structs `coex_dm_8821a_2ant` and `coex_sta_8821a_2ant`.
- Dependencies/integration: this header defines the ABI between the generic coexist core and `halbtc8821a2ant.c`; all exported `ex_btc8821a2ant_*` entrypoints are declared here.
- Risks: `pre_dec_bt_pwr_lvl`/`cur_dec_bt_pwr_lvl` are typed as `bool`, but the implementation passes values like `2` and `4`, so the stored state cannot faithfully represent the programmed level.
- Study notes: use this as the symbol map before reading the `.c`; it explains the profile/status vocabulary the state machine uses.
