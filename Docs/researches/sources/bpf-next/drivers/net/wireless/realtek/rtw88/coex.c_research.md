# Research: sources/bpf-next/drivers/net/wireless/realtek/rtw88/coex.c

Source group: `group-002880-4694711edff0`
Grouped report: `Docs/researches/groups/group-002880-4694711edff0_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtw88/coex.c`
- Purpose: implements the Bluetooth/Wi-Fi coexistence state machine for `rtw88`, including scoreboard handling, TDMA/table selection, antenna-path switching, RF parameter tuning, BT mailbox queries, and debugfs reporting.
- Important structure of the code: `rtw_coex_run_coex()` is the main decision engine. It updates Wi-Fi state, checks BT state, then selects an action path such as `rtw_coex_action_wl_under5g()`, `rtw_coex_action_bt_idle()`, `rtw_coex_action_bt_a2dp_hid()`, `rtw_coex_action_freerun()`, etc. Actions ultimately program coexistence tables, TDMA patterns, antenna routing, and power/gain settings.
- State inputs: Wi-Fi flags (`RTW_FLAG_SCANNING`, `RTW_FLAG_BUSY_TRAFFIC`, power-state flags), throughput stats, RSSI states, channel/bandwidth, BT info C2H payloads, HID metadata, scoreboard bits, efuse antenna-sharing config, and chip capability tables.
- Dependencies: heavy use of chip descriptors (`rtw_chip_info` tables for shared/non-shared antenna table/TDMA/RF profiles), firmware control helpers (`rtw_fw_*`), register IO helpers, LPS/IPS control, delayed work, and optional LTE coexistence indirect registers.
- Integration role: this file is the policy layer for coexistence. Chip-specific ops provide tables and per-chip control hooks, firmware provides BT-side communication, and `coex.c` arbitrates the runtime mode transitions based on live traffic/link state.
- Risks: behavior depends on many magic table indices and undocumented register values, so regressions can be hard to reason about; many decisions hinge on counters and delayed-work timing; request/response paths like `rtw_coex_info_request()` assume mailbox response arrival within `10ms`; several local placeholders are visibly unfinished or fixed (`ant_distance = 10`, `rf4ce_en = false`, `ap_enable = false`, `num_of_active_port = 1`), so some branches are effectively stubbed.
- Debugfs block: `rtw_coex_display_coex_info()` exposes a large observability surface, including derived coexistence mode, scoreboard, TDMA/table cases, BT firmware/version data, traffic counters, PHY error counters, and per-vif/per-sta stats.
- Study notes: first understand the coarse mode split: 5 GHz shortcut, BT-disabled handling, LPS/IPS handling, then profile-driven 2.4 GHz algorithms. After that, map a chosen action to `rtw_coex_table()`, `rtw_coex_tdma()`, and `rtw_coex_set_ant_path()`.
