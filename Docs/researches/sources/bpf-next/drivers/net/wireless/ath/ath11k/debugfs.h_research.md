# Research: sources/bpf-next/drivers/net/wireless/ath/ath11k/debugfs.h

Source group: `group-002730-a14e37ce4220`
Grouped report: `Docs/researches/groups/group-002730-a14e37ce4220_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath11k/debugfs.h`
Purpose: declares the public debugfs-facing interface and the small amount of shared debug ABI/state used by `debugfs.c` and `debugfs_htt_stats.c`. It also provides `CONFIG_ATH11K_DEBUGFS` stubs so callers can compile away debugfs support cleanly.

Important symbols/configuration:
- `enum ath11k_dbg_htt_ext_stats_type` is the user-selectable HTT extended-stats namespace; numeric values are sparse and protocol-significant.
- Direct-buffer-ring tracing types: `enum ath11k_dbg_dbr_event`, `struct ath11k_dbg_dbr_entry`, `struct ath11k_dbg_dbr_data`, `struct ath11k_debug_dbr`.
- HTT request container: `struct debug_htt_stats_req` with flexible `buf[]`, completion, selected `type`, target `pdev_id`, and optional `peer_addr`.
- Size limits: `ATH11K_HTT_STATS_BUF_SIZE` is 512 KiB, `ATH11K_FW_STATS_BUF_SIZE` is 1 MiB, `ATH11K_DEBUG_DBR_ENTRIES_MAX` is 512.
- Packet logging enums (`ath11k_pktlog_filter`, `ath11k_pktlog_mode`, `ath11k_pktlog_enum`) and firmware dbglog enums/`struct ath11k_fw_dbglog`.

Dependencies:
- Includes `hal_tx.h`; other referenced types/macros come from the wider ath11k build through transitive headers.
- Public function declarations tie this header to SoC/PDEV lifecycle, firmware-stats processing, per-VIF debugfs population, and DBR entry capture.

Integration role:
- Central contract between the debugfs implementation and the rest of ath11k. Other code can query runtime debug state through helpers like `ath11k_debugfs_is_extd_rx_stats_enabled()`, `ath11k_debugfs_is_pktlog_lite_mode_enabled()`, and `ath11k_debugfs_rx_filter()`.
- The `#ifdef CONFIG_ATH11K_DEBUGFS` split keeps non-debug builds free of conditional call-site clutter.

Risks:
- The enums look ABI-sensitive: changing numeric assignments would break WMI/HTT request semantics or userspace expectations around debugfs values.
- The no-op stubs in the `#else` path mean callers must not rely on side effects from debugfs helpers in non-debug builds.

Study notes:
- This header is the quickest map of what the subsystem exposes: HTT stats types, pktlog modes, DBR capture structures, and dbglog module IDs.
- The inline helpers show which `ar->debug.*` fields are intended to be consumed outside the debugfs files.
