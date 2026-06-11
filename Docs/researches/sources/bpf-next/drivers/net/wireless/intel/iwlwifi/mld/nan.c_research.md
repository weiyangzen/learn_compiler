# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mld/nan.c

Source group: `group-002812-1184ddbc707f`
Grouped report: `Docs/researches/groups/group-002812-1184ddbc707f_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mld/nan.c`
- Purpose: configures NAN sync support, starts/stops NAN firmware context, and translates NAN-related firmware notifications to cfg80211 events.
- Important symbols/configuration: `iwl_mld_nan_supported()` checks `IWL_UCODE_TLV_CAPA_NAN_SYNC_SUPPORT`; default beacon interval is `IWL_NAN_DISOVERY_BEACON_INTERNVAL_TU`; configuration is serialized into `iwl_nan_config_cmd`.
- Startup/shutdown flow: `iwl_mld_start_nan()` globally blocks EMLSR with `IWL_MLD_EMLSR_BLOCKED_NAN`, allocates an aux station, sends `NAN_CFG_CMD`, and unwinds on failure; `iwl_mld_stop_nan()` removes the firmware context, flushes aux-sta TXQs, cancels queued NAN notifications, removes aux-sta, and unblocks EMLSR.
- Data handling: `iwl_mld_nan_config()` copies cfg80211 NAN configuration, clamps scan timing fields to 8-bit firmware limits, conditionally populates 5 GHz settings, concatenates extra NAN attrs and vendor elems into one buffer, and uses `mld_vif->aux_sta.sta_id`.
- Notification role: cluster join and DW-end handlers validate that `nan_device_vif` exists and NAN is started, then emit `cfg80211_nan_cluster_joined()` / `cfg80211_next_nan_dw_notif()`.
- Risks/study notes: band/channel handling is partly placeholder (`TODO` comments for actual DW channel). Cancellation predicates always return `true`, meaning all queued NAN notifications of that object type are purged on teardown.
