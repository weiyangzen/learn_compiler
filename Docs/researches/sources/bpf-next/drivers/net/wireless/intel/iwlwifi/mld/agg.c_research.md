# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mld/agg.c

Source group: `group-002810-c4d2d501f377`
Grouped report: `Docs/researches/groups/group-002810-c4d2d501f377_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mld/agg.c`
Implements RX BA session management and per-queue reorder buffering for AMPDU traffic: frame release notifications, BAR handling, BA add/remove, in-order release, and timer-based session expiry. Key symbols are `iwl_mld_reorder()`, `iwl_mld_ampdu_rx_start()`, `iwl_mld_ampdu_rx_stop()`, and the firmware command helpers for `RX_BAID_ALLOCATION_CONFIG_CMD`.

This code integrates firmware BAIDs with mac80211 station/TID state using RCU-protected `mld->fw_id_to_ba[]`, per-queue skb lists, and queue sync on DELBA. Risks/study notes: AMSDU handling is carefully special-cased to avoid premature release, timer expiry depends on `last_rx_timestamp` update strategy, and correctness relies on BAID-to-sta/tid mapping invariants being maintained across restart/reconfig.
