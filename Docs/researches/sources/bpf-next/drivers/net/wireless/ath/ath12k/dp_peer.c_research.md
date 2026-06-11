# Research: sources/bpf-next/drivers/net/wireless/ath/ath12k/dp_peer.c

Source group: `group-002740-33113f192490`
Grouped report: `Docs/researches/groups/group-002740-33113f192490_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath12k/dp_peer.c`
- Purpose: datapath peer lifecycle and lookup management for both per-link peers (`ath12k_dp_link_peer`) and aggregate/MLO-aware peers (`ath12k_dp_peer`).
- Important symbols:
  - lookup helpers by vdev/address/pdev/address/address/AST/peerid: `ath12k_dp_link_peer_find_*`, `ath12k_dp_peer_find_*`;
  - map/unmap events: `ath12k_dp_link_peer_map_event()` / `_unmap_event()` create and destroy link peers on HTT events;
  - RCU/rhashtable support: `ath12k_dp_link_peer_rhash_tbl_init()`, `_add()`, `_delete()`;
  - MLO indexing: `ath12k_dp_peer_get_peerid_index()` encodes non-ML peer IDs with device ID to avoid collisions;
  - link assignment: `ath12k_dp_link_peer_assign()` / `_unassign()` connect a link peer to a `dp_peer` and publish RCU pointers.
- Dependencies: `dp_peer.h`, `core.h`, `debug*`, Linux list/rhashtable/RCU/locking primitives, `ath12k_mac_get_ar_by_vdev_id()`, debugfs extended-RX-stats enablement.
- Integration role: central identity layer for RX/TX datapath; normal RX (`dp_rx.c`) and monitor RX (`dp_mon.c`) both resolve peer context through these structures.
- Risks:
  - many helpers require `dp->dp_lock` or `dp_hw->peer_lock`; misuse will race with RCU readers;
  - split-PHY/roaming case explicitly swaps address-hash ownership, so address-based lookup semantics can change across links;
  - `ath12k_dp_link_peer_free()` only frees list membership and `rx_stats`; callers must already have removed hash/RCU exposure correctly.
- Study notes: distinguish `peer_id` lookup from address lookup. For MLO, `ath12k_dp_peer` is the stable STA-level object and `ath12k_dp_link_peer` is the per-link attachment.
