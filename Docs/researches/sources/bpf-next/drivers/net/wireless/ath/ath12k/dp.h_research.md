# Research: sources/bpf-next/drivers/net/wireless/ath/ath12k/dp.h

Source group: `group-002739-7714c6e2729e`
Grouped report: `Docs/researches/groups/group-002739-7714c6e2729e_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath12k/dp.h`
- Purpose: primary common DP header defining ring sizes, cookie/SPT layout, descriptor metadata, DP object layouts, and the arch-ops abstraction used by `dp.c`.
- Important symbols: `struct ath12k_dp`, `struct ath12k_pdev_dp`, `struct dp_srng`, `struct dp_tx_ring`, `struct ath12k_dp_arch_ops`, `struct ath12k_rx_desc_info`, `struct ath12k_tx_desc_info`, and the large set of `DP_*` sizing/count macros. Inline wrappers such as `ath12k_dp_arch_reo_cmd_send()` and `ath12k_dp_to_pdev_dp()` are the key call surface.
- Dependencies/config: pulls in `hw.h`, `dp_htt.h`, `dp_cmn.h`, and `linux/rhashtable.h`. Many macros are parameterized by runtime profile/hardware values from `struct ath12k_base`.
- Integration role: shared contract for common DP code, arch-specific DP ops, RX/TX code, and peer management. It also documents teardown/read-side intent for `dp_pdevs[]` via RCU comments.
- Risks/study notes: several assumptions are encoded as macros rather than runtime validation, especially the SPT/PPT page math and fixed ring sizes. The comments around `dp_pdevs[]` explicitly note possible future RCU removal, so current synchronization semantics are important to preserve when reading adjacent code.
