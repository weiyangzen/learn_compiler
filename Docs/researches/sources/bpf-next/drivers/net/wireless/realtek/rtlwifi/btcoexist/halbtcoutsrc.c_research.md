# Research: sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/btcoexist/halbtcoutsrc.c

Source group: `group-002861-3472177a1c37`
Grouped report: `Docs/researches/groups/group-002861-3472177a1c37_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/btcoexist/halbtcoutsrc.c`
- Purpose: common coexistence backend. It supplies IO helpers, `btc_get`/`btc_set` adapters, H2C/BT mailbox helpers, power-save hooks, and the chip/antenna-count dispatch layer.
- Important symbols/configuration: `exhalbtc_initlize_variables()` installs the function-pointer table into `struct btc_coexist`; `halbtc_get()`/`halbtc_set()` define the main query/action contract used by chip-specific code; `halbtc_send_bt_mp_operation()` implements BT mailbox requests with request-number tagging and completion waiting.
- Dependencies/integration: bridges `rtl_priv`/`rtl_mac`/`rtl_phy`/`rtl_hal` state to chip-specific coexist code; dispatches to `ex_btc8821a2ant_*`, `ex_btc8723b*`, `ex_btc8192e*`, and wifi-only contexts.
- Risks: multiple helpers are stubs or no-ops (`halbtc_leave_low_power`, `halbtc_normal_low_power`, PHYDM queries, BT reg read, debug displays); wifi-only wrappers `exhalbtc_init_hw_config_wifi_only()`, `exhalbtc_scan_notify_wifi_only()`, and `exhalbtc_switch_band_notify_wifi_only()` are empty even though 8822B wifi-only handlers exist; blocking waits and LPS transitions have inline comments questioning whether the call context permits sleeping.
- Study notes: this is the contract layer. Read `exhalbtc_initlize_variables()`, then `halbtc_get()`/`halbtc_set()`, then the `exhalbtc_*` dispatchers.
