# Research: sources/bpf-next/drivers/net/wireless/ti/wl1251/acx.c

Source group: `group-002913-0c8f9895a9ef`
Grouped report: `Docs/researches/groups/group-002913-0c8f9895a9ef_research.md`

## `sources/bpf-next/drivers/net/wireless/ti/wl1251/acx.c`
Purpose: implementation of wl1251 ACX configuration/interrogation helpers used to program firmware information elements and retrieve firmware state.

Important symbols/configuration: nearly every function allocates a packed ACX request struct, fills fields, and calls `wl1251_cmd_configure()` or `wl1251_cmd_interrogate()`; examples include power save (`wl1251_acx_sleep_auth`, `wl1251_acx_wake_up_conditions`), RF/preamble/RTS (`wl1251_acx_tx_power`, `wl1251_acx_set_preamble`, `wl1251_acx_rts_threshold`), filters/monitoring (`wl1251_acx_rx_config`, `wl1251_acx_beacon_filter_*`, `wl1251_acx_low_rssi`, `wl1251_acx_arp_ip_filter`), QoS (`wl1251_acx_ac_cfg`, `wl1251_acx_tid_cfg`), memory/datapath (`wl1251_acx_mem_cfg`, `wl1251_acx_data_path_params`), and BT coexistence (`wl1251_acx_sg_enable`, `wl1251_acx_sg_cfg`).

Dependencies: wl1251 command layer, ACX structure/constant definitions, register/constants from `reg.h`, and power-save helpers.

Integration role: central firmware-control library for the wl1251 core. Other modules use it to translate driver policy into firmware configuration words and query stats/version/memory maps.

Risks: many hardware/firmware defaults are hardcoded; error handling is mostly shallow logging plus return codes; several comments flag uncertainty or incomplete behavior (`FIXME` in data-path params and PD threshold); allocation-per-command is simple but chatty.

Study notes: this file is easiest to understand by grouping functions into themes: identity/keys, power-save, RF/MAC tuning, filtering/roaming, QoS, memory/datapath, stats/version. Most functions are thin wrappers around ACX structs from `acx.h`.
