# Research: sources/bpf-next/drivers/net/wireless/ath/ath11k/peer.c

Source group: `group-002735-2d5f2504f567`
Grouped report: `Docs/researches/groups/group-002735-2d5f2504f567_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath11k/peer.c`
- Purpose: manages peer object lifetime and lookup across firmware map/unmap events, WMI peer create/delete commands, and fast lookup tables.
- Important symbols: list-based find helpers plus rhashtable-backed `ath11k_peer_find_by_addr()` / `find_by_id()`; create/delete wait paths use `peer_mapping_wq` and `peer_delete_done`; `ath11k_peer_rhash_add/delete` maintain dual indexes.
- Dependencies: ath11k core locks (`base_lock`, `tbl_mtx_lock`, `conf_mutex`), WMI peer commands, Linux rhashtable, wait queues/completions, and `ath11k_sta` metadata setup.
- Integration role: firmware HTT/WMI peer mapping events create/remove backing `struct ath11k_peer`; higher MAC logic uses these objects for station state, security type, RX TIDs, and TCL metadata peer-id tagging.
- Risks/study notes: concurrency is the main topic here. List and hash tables are updated under both `base_lock` and `tbl_mtx_lock`; create/delete has a band-transition special case where the same MAC may exist briefly on another `vdev_id`. Fallback delete during failed create is important for consistency.
