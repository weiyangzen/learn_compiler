# Research: sources/bpf-next/drivers/net/wireless/ath/ath10k/debug.h

Source group: `group-002721-8c67a5e6d94e`
Grouped report: `Docs/researches/groups/group-002721-8c67a5e6d94e_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath10k/debug.h`
- Purpose: declarations, feature flags, debug masks, packet-log metadata, and compile-time stubs for the diagnostics layer.
- Important symbols/config:
  - `enum ath10k_debug_mask` defines module debug categories used by `ath10k_dbg`.
  - `enum ath10k_pktlog_filter`, `struct ath10k_pktlog_hdr`, and `ATH10K_FW_STATS_BUF_SIZE` support packet logging and stats tooling.
  - Exposes debug APIs conditionally; when debugfs/debug support is off, inline stubs preserve call sites without feature code.
- Dependencies/integration:
  - Includes `trace.h`; `ath10k_dbg` macro short-circuits unless either debug mask or tracing is enabled.
  - Bridges `debug.c` into the rest of the driver and into mac80211 ethtool/debugfs hooks.
- Risks:
  - Conditional stubs change semantics subtly: some functions become no-ops, some free passed allocations, and some macro pointers become `NULL`.
  - `ath10k_dbg` behavior depends on both runtime mask and tracepoint enablement, which can confuse expectations when debug output appears absent/present.
- Study notes:
  - This header is the contract for what debug features other ath10k files may assume.
  - Pay attention to the non-debug stub implementations; they document ownership expectations for objects like TPC stats buffers.
