# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/dvm/tx.c

Source group: `group-002804-f5e77c68395f`
Grouped report: `Docs/researches/groups/group-002804-f5e77c68395f_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/dvm/tx.c`
Owns the DVM transmit path: building firmware `REPLY_TX` commands, selecting rates/flags/crypto, mapping TIDs to ACs, assigning sequence numbers, and pushing frames through `iwl_trans_tx()`. It also manages AMPDU aggregation queue lifecycle (`iwlagn_tx_agg_start/stop/flush/oper`) and consumes TX/BA firmware responses to reclaim skbs, update mac80211 status, and drive queue/aggregation state. Dependencies are heavy on mac80211, transport reclaim semantics, station/TID bookkeeping, and firmware status encodings; the highest-risk areas are aggregation state races, sequence-number correctness, and the explicit FIXME around non-bufferable frames to sleeping stations.
