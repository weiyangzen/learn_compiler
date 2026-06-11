# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mvm/time-sync.c

Source group: `group-002820-34dfcf73dfb2`
Grouped report: `Docs/researches/groups/group-002820-34dfcf73dfb2_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mvm/time-sync.c`
- Purpose: time-synchronization support for timing measurement / FTM exchanges with firmware-generated timestamps.
- Important symbols: `iwl_mvm_init_time_sync()` initializes the pending-frame queue; `iwl_mvm_time_sync_msmt_event()` attaches T2/T3 RX-side timestamps; `iwl_mvm_time_sync_msmt_confirm_event()` attaches T1/T4 TX/ACK timestamps; `iwl_mvm_time_sync_config()` programs firmware peer/protocol selection.
- Dependencies: depends on `iwl_time_sync_data` state inside `mvm`, `iwl_mvm_ptp_get_adj_time()` for clock-domain adjustment, firmware notifications carrying split hi/lo timestamp fields, and mac80211 RX/TX status reporting APIs.
- Integration role: bridges firmware timing-measurement notifications back into normal skb delivery so upper layers see hardware timestamps on the corresponding action frames.
- Risks: only one peer is supported, and the code assumes at most one meaningful queued skb; unmatched queued frames are dropped as obsolete. Matching is based on peer MAC plus dialog token, so duplicate-token corner cases could matter.
- Study notes: the queue discipline is intentionally lossy. `iwl_mvm_time_sync_find_skb()` dequeues until it finds a match, discarding older unmatched frames.
