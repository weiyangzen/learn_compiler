## `sources/bpf-next/drivers/net/wireless/ath/ath12k/debugfs_htt_stats.h`
- Purpose: protocol/schema header for ath12k HTT extended statistics debugfs support. It defines the host request state, target-to-host message layout, stat type/tag enums, and a very large set of `__packed` TLV payload structs for firmware-uploaded stats.
- Important symbols: `ATH12K_HTT_STATS_BUF_SIZE`, cookie masks/magic, `struct ath12k_htt_extd_stats_msg`, `enum ath12k_dbg_htt_ext_stats_type`, `enum ath12k_dbg_htt_tlv_tag`, and `struct debug_htt_stats_req`. The only visible callable API is `ath12k_debugfs_htt_stats_register()` plus the conditional `ath12k_debugfs_htt_ext_stats_handler()`.
- Dependencies/config: depends on `dp_htt.h` types and Linux bitfield/endian helpers (`GENMASK`, `BIT`, `__le32`, `DECLARE_FLEX_ARRAY`, `completion`, `ETH_ALEN`). `CONFIG_ATH12K_DEBUGFS` gates the runtime handler.
- Integration role: this is the ABI contract between firmware HTT ext-stats uploads and the driver-side parser/debugfs presentation. `dp_htt.c` sends `HTT_H2T_MSG_TYPE_EXT_STATS_CFG` requests, and the T2H dispatcher routes `HTT_T2H_MSG_TYPE_EXT_STATS_CONF` into the handler declared here.
- Risks/study notes: this file is ABI-sensitive and heavily size/alignment-dependent; every struct is little-endian and packed. There are maintenance hazards visible in-header: repeated macro names with reused values, typo-like identifiers such as `ATH12K_DGB_HTT_EXT_STATS_PDEV_MBSSID_CTRL_FRAME`, and many flexible-array TLVs that require strict external length validation.

## `sources/bpf-next/drivers/net/wireless/ath/ath12k/debugfs_sta.c`
- Purpose: exposes per-link station RX statistics through debugfs and provides a debugfs write path to reset those counters.
- Important symbols: `ath12k_dbg_sta_dump_rate_stats()` formats rate histograms; `ath12k_dbg_sta_dump_rx_stats()` reads peer RX stats from DP state; `ath12k_dbg_sta_reset_rx_stats()` resets them; `fops_rx_stats`/`fops_reset_rx_stats` back the debugfs files; `ath12k_debugfs_link_sta_op_add()` creates the entries.
- Dependencies/config: pulls in `debugfs_sta.h`, `core.h`, `peer.h`, `debugfs_htt_stats.h`, `debugfs.h`, and `dp_cmn.h`. It depends on `ath12k_debugfs_is_extd_rx_stats_enabled()`, `ath12k_dp_link_peer_find_by_addr()`, and `ath12k_dp_link_peer_reset_rx_stats()`.
- Integration role: this is the user-facing debugfs presentation layer for RX stats already accumulated in the DP peer object. It is wired into link-sta add flow and only activates when extended RX stats are enabled.
- Risks/study notes: the read path holds `dp->dp_lock` while formatting the full output buffer, so a slow debugfs read can extend lock hold time. `he_rates_avail` is computed and threaded through but unused in the visible formatter. The detailed `rx_rate[bw][gi][nss][mcs]` report only iterates `mcs` up to `HAL_RX_MAX_MCS_HT`, while separate counters print HE/EHT ranges, so study both representations before assuming full per-MCS coverage.

## `sources/bpf-next/drivers/net/wireless/ath/ath12k/debugfs_sta.h`
- Purpose: small debugfs-station header that declares the link-sta debugfs add hook and the RX stats buffer size.
- Important symbols: `ATH12K_STA_RX_STATS_BUF_SIZE` and `ath12k_debugfs_link_sta_op_add()`.
- Dependencies/config: includes `mac80211.h` and `core.h`; the function declaration is only present under `CONFIG_ATH12K_DEBUGFS`.
- Integration role: compile-time interface between generic ath12k station/link handling and the debugfs implementation in `debugfs_sta.c`.
- Risks/study notes: no logic here; the main thing to track is the config guard, since callers must tolerate the symbol being absent when debugfs is disabled.

## `sources/bpf-next/drivers/net/wireless/ath/ath12k/dp.c`
- Purpose: core ath12k data-path bring-up/teardown code. It handles peer RX/TID setup, SRNG allocation and MSI wiring, TX bank profiles, link-descriptor pools, cookie-converter/SPT setup, REO LUT allocation, and per-pdev DP allocation.
- Important symbols: `ath12k_dp_peer_setup()/cleanup()`, `ath12k_dp_srng_setup()`, `ath12k_dp_link_desc_setup()/cleanup()`, `ath12k_dp_cc_init()/cleanup()`, `ath12k_dp_setup()/cleanup()`, `ath12k_dp_vdev_tx_attach()`, and the bank-profile helpers. The cookie/SPT logic is centered on `ath12k_dp_cc_cookie_gen()`, `ath12k_dp_get_rx_desc()`, and `ath12k_dp_get_tx_desc()`.
- Dependencies/config: depends on HAL/HIF/WMI helpers for ring setup and CMEM programming, and on DP arch ops for RX queue/TID work. Many sizes come from `ab->profile_param->dp_params` and `ab->hw_params`.
- Integration role: this is the common DP lifecycle implementation behind `ath12k_dp_cmn_device_init()/deinit()` and per-vdev/per-peer attach paths. It establishes the DMA-visible ring and descriptor infrastructure that the HTT and RX/TX paths use later.
- Risks/study notes: visible failure-path hazards exist. `ath12k_dp_setup()` has an inline `FIXME` noting `tx_status` allocations are not properly freed on one error path. `ath12k_dp_srng_setup()` allocates coherent memory before the ring-type switch and can return `-EINVAL` on an unsupported type without freeing that allocation. Locking is mixed between spinlocks, mutexes, and RCU; teardown/read-side assumptions in `dp_pdevs[]` deserve careful follow-up.

## `sources/bpf-next/drivers/net/wireless/ath/ath12k/dp.h`
- Purpose: primary common DP header defining ring sizes, cookie/SPT layout, descriptor metadata, DP object layouts, and the arch-ops abstraction used by `dp.c`.
- Important symbols: `struct ath12k_dp`, `struct ath12k_pdev_dp`, `struct dp_srng`, `struct dp_tx_ring`, `struct ath12k_dp_arch_ops`, `struct ath12k_rx_desc_info`, `struct ath12k_tx_desc_info`, and the large set of `DP_*` sizing/count macros. Inline wrappers such as `ath12k_dp_arch_reo_cmd_send()` and `ath12k_dp_to_pdev_dp()` are the key call surface.
- Dependencies/config: pulls in `hw.h`, `dp_htt.h`, `dp_cmn.h`, and `linux/rhashtable.h`. Many macros are parameterized by runtime profile/hardware values from `struct ath12k_base`.
- Integration role: shared contract for common DP code, arch-specific DP ops, RX/TX code, and peer management. It also documents teardown/read-side intent for `dp_pdevs[]` via RCU comments.
- Risks/study notes: several assumptions are encoded as macros rather than runtime validation, especially the SPT/PPT page math and fixed ring sizes. The comments around `dp_pdevs[]` explicitly note possible future RCU removal, so current synchronization semantics are important to preserve when reading adjacent code.

## `sources/bpf-next/drivers/net/wireless/ath/ath12k/dp_cmn.h`
- Purpose: smaller common-DP header for shared cross-device/link-VIF/peer-facing types and DP entry points.
- Important symbols: `MAX_DP_PEER_LIST_SIZE`, `struct ath12k_dp_hw`, `struct ath12k_dp_hw_group`, `struct ath12k_dp_link_vif`, `struct ath12k_dp_vif`, `struct ath12k_per_peer_tx_stats`, `struct ath12k_dp_peer_create_params`, and `struct ath12k_dp_link_peer_rate_info`.
- Dependencies/config: includes `cmn_defs.h`; it relies on types declared elsewhere for peers, stations, rate info, and HW groups.
- Integration role: bridges common DP state with higher-level VIF/peer objects. `ath12k_dp_link_vif` is the per-link TX metadata/search configuration that `dp.c` populates during vdev attach.
- Risks/study notes: peer-table sizing is statically rounded to `16384` based on the comment’s ML peer-ID assumptions; any future scaling changes need to revisit this constant. The per-link arrays in `ath12k_dp_vif` make link-id indexing correctness important across the codebase.

## `sources/bpf-next/drivers/net/wireless/ath/ath12k/dp_htt.c`
- Purpose: HTT transport implementation for DP. It connects the HTC HTT service, formats host-to-target HTT control messages, parses selected target-to-host TLVs/events, and updates peer/pdev stats from PPDU reports.
- Important symbols: `ath12k_dp_htt_connect()`, `ath12k_dp_htt_htc_t2h_msg_handler()`, `ath12k_dp_htt_tlv_iter()`, `ath12k_htt_pull_ppdu_stats()`, `ath12k_update_per_peer_tx_stats()`, `ath12k_dp_tx_htt_srng_setup()`, `ath12k_dp_tx_htt_h2t_ver_req_msg()`, `ath12k_dp_tx_htt_h2t_ext_stats_req()`, and the RX/TX monitor filter setup helpers.
- Dependencies/config: depends on HTC transport, peer lookup helpers, HAL SRNG parameter helpers, debugfs ext-stats hooks, and DP peer/pdev state. HTT message/bitfield definitions come from `dp_htt.h`.
- Integration role: outbound path for SRNG/monitor/stats setup messages and inbound dispatcher for version, peer map/unmap, PPDU stats, extended stats, and MLO timestamp offset indications.
- Risks/study notes: `ath12k_dp_htt_tlv_iter()` only short-circuits on `-ENOMEM`; other iterator errors like `-EINVAL` are effectively ignored and the function still returns `0`, which weakens parse-error propagation. In `ath12k_dp_tx_htt_tx_filter_setup()`, the visible `tx_mon_data_filter` and `tx_mon_ctrl_filter` branches appear to program `CTRL` and `DATA` packet types respectively, which is worth verifying. PPDU delay-BA backup/restore also depends on peer-local transient state (`delayba_flag`) across multiple events.

## `sources/bpf-next/drivers/net/wireless/ath/ath12k/dp_htt.h`
- Purpose: HTT wire-format header for ath12k DP. It defines H2T/T2H message types, bitfields, ring identifiers, RX/TX filter encodings, PPDU stats TLVs, MLO offset messages, and extended-stats request structures.
- Important symbols: HTT metadata masks (`HTT_TCL_META_DATA_*`), message enums (`enum htt_h2t_msg_type`, `enum htt_t2h_msg_type`), SRNG setup structs, `struct htt_rx_ring_tlv_filter`, `struct htt_tx_ring_tlv_filter`, PPDU stats structs (`htt_ppdu_stats_*`), and `struct htt_ext_stats_cfg_cmd`.
- Dependencies/config: consumed directly by `dp.c`, `dp_htt.c`, and `debugfs_htt_stats.h`. The header assumes Linux endian/bitfield helpers and ath12k/HAL constants from included headers.
- Integration role: ABI contract for both control-plane setup and telemetry. `dp_htt.c` is the main implementation consumer, while `debugfs_htt_stats.h` extends the ext-stats half of the protocol.
- Risks/study notes: the file is dense with overloaded fields and strict little-endian bit layouts, so parser/encoder mistakes are easy. There are visible maintenance smells: duplicated macro names for TX ring selection fields, several `FLASG` typos in macro names, and semantics like overloaded `pdev_id` that vary by ring/message type.
