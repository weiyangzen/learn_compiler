# Research: sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/btcoexist/halbtc8723b1ant.h

Source group: `group-002859-e675cdbc65a0`
Grouped report: `Docs/researches/groups/group-002859-e675cdbc65a0_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/btcoexist/halbtc8723b1ant.h`

- Purpose: declarations, enums, and state structs for the RTL8723B 1-antenna coexistence module.
- Important symbols/configuration: BT info masks (`BT_INFO_8723B_1ANT_B_*`), A2DP-rate helper macro, RSSI tolerance, and `BT_8723B_1ANT_WIFI_NOISY_THRESH`; enums define BT info sources, BT states, Wi-Fi states, and coexistence algorithms; `struct coex_dm_8723b_1ant` tracks antenna position, PS-TDMA settings, LPS/RPWM, rate limits, ARP count, and latest error condition; `struct coex_sta_8723b_1ant` adds richer telemetry than 8192E, including disable detection, special-packet counters, scan AP count, CRC counters, CCK lock state, A2DP bit pool, and cut version.
- Dependencies: relies on common driver/kernel types and the shared coexistence framework definitions supplied outside this header.
- Integration role: this is the exported API surface for the 8723B-specific coexistence engine, including power-on, PnP, RF-status, and runtime notification hooks.
- Risks: the header contains a duplicate declaration of `ex_btc8723b1ant_pnp_notify()`, which is harmless in C but noisy and easy to miss during maintenance; the dense DM/STA structs mirror complex heuristic code, so field meaning should be checked against the `.c` implementation before reuse.
- Study notes: the Wi-Fi status enum is important because several `.c` helpers dispatch on these synthetic states rather than raw framework booleans; the extra telemetry fields in `coex_sta_8723b_1ant` explain much of the additional complexity in the 1-ant implementation.
