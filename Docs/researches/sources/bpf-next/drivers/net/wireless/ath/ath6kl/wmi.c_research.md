# Research: sources/bpf-next/drivers/net/wireless/ath/ath6kl/wmi.c

Source group: `group-002752-0e13ad6937cf`
Grouped report: `Docs/researches/groups/group-002752-0e13ad6937cf_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath6kl/wmi.c`
- Purpose: host-side implementation of the ath6kl WMI control/data protocol. It builds firmware command packets, parses firmware events, manages per-AC stream state, and bridges firmware activity into cfg80211/mac80211-facing driver callbacks.
- Important symbols: `ath6kl_wmi_cmd_send()` is the central transmit path; `ath6kl_wmi_proc_events()`/`ath6kl_wmi_proc_events_vif()` are the event dispatchers; `ath6kl_wmi_sync_point()` coordinates control/data ordering across WMM endpoints; `ath6kl_wmi_connect_cmd()`, scan/power/key/WoW/P2P helpers are the public command builders; `ath6kl_wmi_get_rate()` maps firmware rate indices through `wmi_rate_tbl*`.
- Data-path helpers: `ath6kl_wmi_dix_2_dot3()`, `ath6kl_wmi_dot3_2_dix()`, `ath6kl_wmi_dot11_hdr_remove()`, and `ath6kl_wmi_data_hdr_add()` handle encapsulation and WMI metadata/header insertion. `ath6kl_wmi_implicit_create_pstream()` derives WMM priority and opportunistically creates implicit QoS streams.
- Dependencies/integration: tightly coupled to `struct wmi`/protocol structs from `wmi.h`, endpoint mapping from HTC, Linux networking (`sk_buff`, `ethhdr`, `iphdr`), cfg80211 event APIs, regulatory tables from `regd*.h`, and many driver-local callbacks such as `ath6kl_connect_event()`, `ath6kl_control_tx()`, `ath6kl_indicate_tx_activity()`, `ath6kl_tm_rx_event()`.
- Risks: several explicit locking concerns (`ath6kl_get_vif_by_index()` and `ath6kl_wmi_relinquish_implicit_pstream_credits()` have `FIXME` notes); many parsers do only minimal length checks and then walk variable-length payloads; `ath6kl_wmi_delete_pstream_cmd()` updates `wmi->fat_pipe_exist` outside the protected section; `ath6kl_wmi_tx_status_event_rx()` tracks only one outstanding copied management frame; `wmi->traffic_class == 100` workaround is documented as nonsensical.
- Study notes: this file is the behavioral center of ath6kl firmware interaction. Read it alongside `wmi.h` to understand wire layout, then trace from `ath6kl_wmi_cmd_send()` outward to specific command builders and from `ath6kl_wmi_control_rx()` inward to cfg80211 callbacks.
