# Research: sources/bpf-next/drivers/net/wireless/ath/ath11k/peer.h

Source group: `group-002735-2d5f2504f567`
Grouped report: `Docs/researches/groups/group-002735-2d5f2504f567_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath11k/peer.h`
- Purpose: defines `struct ath11k_peer` and declares peer-management APIs.
- Important symbols: peer identity (`vdev_id`, `addr`, `peer_id`, `ast_hash`, `hw_peer_id`, `pdev_idx`), per-peer security state, RX TIDs, key slots, and the two `rhash_head` members for ID/address indexing.
- Dependencies: relies on types from mac80211, DP, WMI, and ath11k core headers included elsewhere.
- Integration role: shared data model for peer management, data path security, and station association state.
- Risks/study notes: comment says `keys[]` are protected by `ab->data_lock`; callers need to respect that separation from the base/table locks used for lifetime management.
