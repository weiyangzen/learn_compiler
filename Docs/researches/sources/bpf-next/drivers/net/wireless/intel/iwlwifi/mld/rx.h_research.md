# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mld/rx.h

Source group: `group-002812-1184ddbc707f`
Grouped report: `Docs/researches/groups/group-002812-1184ddbc707f_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mld/rx.h`
- Purpose: declarations for RX MPDU handling, RX queue synchronization, mac80211 handoff, and PHY air-sniffer notifications.
- Important ABI/configuration: defines `enum iwl_mld_internal_rxq_notif_type`, packed `struct iwl_mld_internal_rxq_notif`, and `struct iwl_mld_rx_queues_sync` cookie/state tracking used for inter-RX-queue coordination.
- Integration role: shared between RX datapath code and any subsystem that needs to synchronize RSS queues before mutating reorder/BA state.
- Study notes: header guard comment ends with `__iwl_mld_agg_h__`, which looks like a stale typo rather than functional logic.
