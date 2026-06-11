# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/dvm/sta.c

Source group: `group-002803-5f802870e3bc`
Grouped report: `Docs/researches/groups/group-002803-5f802870e3bc_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/dvm/sta.c`
- Purpose: manages firmware station-table entries, per-station link-quality commands, broadcast/BSSID pseudo-stations, HT station flags, aggregation state, and static/dynamic crypto key programming.
- Important symbols/configuration: `iwl_send_add_sta()`/`iwl_send_remove_station()` are the firmware station-table RPCs; `iwl_prep_station()` and `iwl_add_station_common()` allocate/prepare driver entries; `iwl_send_lq_cmd()` pushes `iwl_link_quality_cmd`; `iwl_restore_stations()` rebuilds firmware station state after RXON clears it; `iwl_set_default_wep_key()` / `iwl_set_dynamic_key()` install static and mapped keys; `iwl_sta_rx_agg_start()` / `_stop()` program BA receive state.
- Dependencies: rate metadata and LQ layout from `rs.h`; RXON context and association state from `rxon.c`; mac80211 HT/key helpers; firmware station/key command formats from driver headers.
- Integration role: synchronizes driver bookkeeping (`priv->stations[]`, `sta_lock`, key table bits) with firmware station and key tables. It is also the storage point for current LQ commands that rate scaling later updates or restores.
- Risks: correctness depends on `IWL_STA_DRIVER_ACTIVE`, `IWL_STA_UCODE_ACTIVE`, and `IWL_STA_UCODE_INPROGRESS` bookkeeping. RXON disconnects clear firmware station state, so restore ordering matters. `is_lq_table_valid()` guards against sending HT rates after HT was disabled, which indicates known transient ordering hazards between RXON and LQ updates.
- Study notes: trace the normal station path `iwl_prep_station()` -> `iwl_send_add_sta()` -> `iwl_send_lq_cmd()`. Broadcast and IBSS/BSSID stations are special local entries with separately allocated LQ commands. Crypto handling splits into static WEP tables per context and dynamic mapped keys per station.
