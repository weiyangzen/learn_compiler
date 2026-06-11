# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mld/time_sync.c

Source group: `group-002813-ca6dbfae8b82`
Grouped report: `Docs/researches/groups/group-002813-ca6dbfae8b82_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mld/time_sync.c`
- Purpose: manages one-peer firmware time-sync/timing-measurement support, queues matching frames, and stamps them with PTP-adjusted hardware timestamps on notification/confirm events.
- Important symbols: `iwl_mld_time_sync_config()`, `iwl_mld_time_sync_fw_config()`, `iwl_mld_time_sync_frame()`, queue matcher `iwl_mld_time_sync_find_skb()`, handlers `iwl_mld_handle_time_msmt_notif()` / `iwl_mld_handle_time_sync_confirm_notif()`.
- Dependencies/integration: relies on `mld->time_sync`, PTP adjustment helper `iwl_mld_ptp_get_adj_time()`, timing-measurement/FTM frame predicates, SKB queues, and firmware notifications carrying `t1..t4`.
- Risks: firmware supports only one peer; unmatched queued frames are dropped if notifications arrive out of order or never arrive; queue operations happen under RCU with internal SKB queue locking semantics, so ordering assumptions are important.
- Study notes: the queue is keyed by peer address and dialog token; RX path stamps `hwtstamp` plus `ack_tx_hwtstamp`, TX confirm path stamps `hwtstamp` plus `ack_hwtstamp`.
