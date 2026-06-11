# Research: sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8723ae/hal_btc.c

Source group: `group-002872-7f9dad40de04`
Grouped report: `Docs/researches/groups/group-002872-7f9dad40de04_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8723ae/hal_btc.c`
Purpose: main Bluetooth coexistence policy engine for RTL8723AE, including H2C/C2H handling, hardware counter monitoring, and policy application.

Important symbols/configuration:
- `rtl8723e_dm_bt_turn_off_bt_coexist_before_enter_lps()` disables coexistence logic before IPS/LPS transitions.
- `rtl_8723e_bt_wifi_media_status_notify()` sends media/channel/bandwidth status to firmware via H2C `0x19`.
- `rtl8723e_dm_bt_set_bt_dm()` is the central actuator: compares new `struct btdm_8723` policy against cached state and programs FW/SW/HW coexist controls.
- `_rtl8723e_dm_bt_coexist_2_ant()` chooses policy based on BT info flags, Wi-Fi state, BT counters, and inquiry/page activity.
- `rtl8723e_dm_bt_coexist_8723()` is the top-level periodic executor: query BT info, read counters, check BT enabled, dispatch 1-ant vs 2-ant policy.
- `rtl_8723e_c2h_command_handle()` parses firmware C2H events, especially `C2H_V0_BT_INFO`, and feeds BT-info parsing/state updates.

Dependencies:
- Depends on `hal_bt_coexist.h`, `fw.h`, `phy.h`, `def.h`, and shared `rtl8723com/phy_common.h`.
- Uses many H2C command IDs as raw literals (`0x3a`, `0x21`, `0x14`, `0x33`, etc.).
- Shares global coexistence state through `rtlpriv->btcoexist` and file-static `hal_coex_8723`.

Integration role: this is the policy layer bridging Wi-Fi runtime state, firmware BT reports, and concrete coexistence programming.

Risks:
- Large amount of policy is encoded as magic register values and H2C byte sequences; behavior is difficult to verify without hardware knowledge.
- Coexistence decisions rely on cached global state and hysteresis; stale C2H or missed counter updates can skew policy.
- Many firmware command IDs are unnamed numerically in code, which obscures protocol intent.
- The 1-antenna coexist path is effectively unimplemented (`_rtl8723e_dm_bt_coexist_1_ant()` returns immediately).

Study notes: read in this order: C2H parser, BT counter monitor, `_rtl8723e_dm_bt_coexist_2_ant()`, then `rtl8723e_dm_bt_set_bt_dm()`. That reconstructs the full control loop.
