# Research: sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8723ae/hal_bt_coexist.c

Source group: `group-002872-7f9dad40de04`
Grouped report: `Docs/researches/groups/group-002872-7f9dad40de04_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8723ae/hal_bt_coexist.c`
Purpose: low-level Bluetooth coexistence helpers for 8723AE, mostly state classification and simple hardware/FW knobs.

Important symbols/configuration:
- `_rtl8723_dm_bt_check_wifi_state()` derives coexistence state bits from Wi-Fi traffic mode and channel width.
- `rtl8723e_dm_bt_check_coex_rssi_state()` and `...state1()` implement hysteretic RSSI-state classification against configurable thresholds.
- `rtl8723e_dm_bt_get_rx_ss()` provides the coexistence RSSI input.
- `rtl8723e_dm_bt_balance()`, `rtl8723e_dm_bt_agc_table()`, `rtl8723e_dm_bt_bb_back_off_level()` push coexistence knobs into H2C or direct RF/BB writes.
- `rtl8723e_dm_bt_*_all_off()` wrappers gate full FW/SW/HW coexist disable flows.

Dependencies:
- Calls into PHY register helpers, FW H2C sender, and higher-level coexist entry points in `hal_btc.c`.
- Uses coexistence bit definitions from `hal_bt_coexist.h`.

Integration role: utility layer beneath the policy engine in `hal_btc.c` and the DM watchdog in `dm.c`.

Risks:
- `rtl8723e_dm_bt_reject_ap_aggregated_packet()` is a stub, so policy may request a behavior that is never enforced.
- `bt_operation_on` is a file-static global, so coexistence state depends on hidden shared mutable state.
- Hysteresis logic mutates bitfields and “previous” state variables; debugging requires watching both.

Study notes: this file mostly provides primitives; the actual policy selection happens in `hal_btc.c`.
