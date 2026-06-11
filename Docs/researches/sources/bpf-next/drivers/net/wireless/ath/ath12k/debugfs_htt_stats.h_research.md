# Research: sources/bpf-next/drivers/net/wireless/ath/ath12k/debugfs_htt_stats.h

Source group: `group-002739-7714c6e2729e`
Grouped report: `Docs/researches/groups/group-002739-7714c6e2729e_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath12k/debugfs_htt_stats.h`
- Purpose: protocol/schema header for ath12k HTT extended statistics debugfs support. It defines the host request state, target-to-host message layout, stat type/tag enums, and a very large set of `__packed` TLV payload structs for firmware-uploaded stats.
- Important symbols: `ATH12K_HTT_STATS_BUF_SIZE`, cookie masks/magic, `struct ath12k_htt_extd_stats_msg`, `enum ath12k_dbg_htt_ext_stats_type`, `enum ath12k_dbg_htt_tlv_tag`, and `struct debug_htt_stats_req`. The only visible callable API is `ath12k_debugfs_htt_stats_register()` plus the conditional `ath12k_debugfs_htt_ext_stats_handler()`.
- Dependencies/config: depends on `dp_htt.h` types and Linux bitfield/endian helpers (`GENMASK`, `BIT`, `__le32`, `DECLARE_FLEX_ARRAY`, `completion`, `ETH_ALEN`). `CONFIG_ATH12K_DEBUGFS` gates the runtime handler.
- Integration role: this is the ABI contract between firmware HTT ext-stats uploads and the driver-side parser/debugfs presentation. `dp_htt.c` sends `HTT_H2T_MSG_TYPE_EXT_STATS_CFG` requests, and the T2H dispatcher routes `HTT_T2H_MSG_TYPE_EXT_STATS_CONF` into the handler declared here.
- Risks/study notes: this file is ABI-sensitive and heavily size/alignment-dependent; every struct is little-endian and packed. There are maintenance hazards visible in-header: repeated macro names with reused values, typo-like identifiers such as `ATH12K_DGB_HTT_EXT_STATS_PDEV_MBSSID_CTRL_FRAME`, and many flexible-array TLVs that require strict external length validation.
