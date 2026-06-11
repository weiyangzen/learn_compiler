# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mld/stats.c

Source group: `group-002813-ca6dbfae8b82`
Grouped report: `Docs/researches/groups/group-002813-ca6dbfae8b82_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mld/stats.c`
- Purpose: requests firmware statistics, converts them into mac80211 station info, and uses periodic stats to drive signal/CQM/EMLSR/scan traffic-load decisions.
- Important symbols: `iwl_mld_send_fw_stats_cmd()`, `iwl_mld_fw_stats_to_mac80211()`, `iwl_mld_sta_stats_fill_txrate()`, `iwl_mld_request_periodic_fw_stats()`, `iwl_mld_handle_stats_oper_notif()`, traffic-load helpers `iwl_mld_stats_load_percentage()` / `...recalc_traffic_load()`.
- Dependencies/integration: relies on system/statistics firmware notifications, `mld->fw_id_to_link_sta`, `scan.c`’s `mld->scan.traffic_load`, EMLSR APIs, and mac80211 `station_info`/CQM callbacks.
- Risks: `iwl_mld_mac80211_sta_statistics()` explicitly bails out for multi-active-link EMLSR cases, so reported stats are incomplete in that mode; load percentage uses deltas between periodic notifications and ignores short windows under 500 ms.
- Study notes: read three layers separately: on-demand stats collection, txrate decoding from `last_rate_n_flags`, and periodic-stat side effects on scan/EMLSR behavior.
