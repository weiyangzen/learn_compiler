# Research: sources/bpf-next/drivers/net/wireless/ath/ath12k/dp_cmn.h

Source group: `group-002739-7714c6e2729e`
Grouped report: `Docs/researches/groups/group-002739-7714c6e2729e_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath12k/dp_cmn.h`
- Purpose: smaller common-DP header for shared cross-device/link-VIF/peer-facing types and DP entry points.
- Important symbols: `MAX_DP_PEER_LIST_SIZE`, `struct ath12k_dp_hw`, `struct ath12k_dp_hw_group`, `struct ath12k_dp_link_vif`, `struct ath12k_dp_vif`, `struct ath12k_per_peer_tx_stats`, `struct ath12k_dp_peer_create_params`, and `struct ath12k_dp_link_peer_rate_info`.
- Dependencies/config: includes `cmn_defs.h`; it relies on types declared elsewhere for peers, stations, rate info, and HW groups.
- Integration role: bridges common DP state with higher-level VIF/peer objects. `ath12k_dp_link_vif` is the per-link TX metadata/search configuration that `dp.c` populates during vdev attach.
- Risks/study notes: peer-table sizing is statically rounded to `16384` based on the comment’s ML peer-ID assumptions; any future scaling changes need to revisit this constant. The per-link arrays in `ath12k_dp_vif` make link-id indexing correctness important across the codebase.
