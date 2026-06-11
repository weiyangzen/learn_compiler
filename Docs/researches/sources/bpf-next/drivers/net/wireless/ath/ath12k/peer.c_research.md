# Research: sources/bpf-next/drivers/net/wireless/ath/ath12k/peer.c

Source group: `group-002741-0b2189fef0fb`
Grouped report: `Docs/researches/groups/group-002741-0b2189fef0fb_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath12k/peer.c`
- Purpose: manages peer creation/deletion and link-station lookup state, including MLO link-peer deletion coordination and an address-indexed rhashtable for `ath12k_link_sta`.
- Important symbols/config: wait helpers around DP peer mapping, `ath12k_peer_create()`, `ath12k_peer_delete()`, `ath12k_peer_mlo_link_peers_delete()`, `ath12k_peer_ml_alloc()`, and the `ath12k_link_sta_rhash_*` table lifecycle/helpers.
- Dependencies/integration/risk notes: depends on DP peer APIs, WMI peer create/delete commands, mac80211 station/vif objects, wiphy locking, completions, and MLO link metadata. Main risks are racey sequencing between WMI responses and DP map/unmap events, manual `ar->num_peers` accounting, partial failure during multi-link delete, and assumptions that created peers become visible in DP before cleanup fallback runs.
