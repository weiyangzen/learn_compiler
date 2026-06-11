# Research: sources/bpf-next/drivers/net/wireless/ath/ath11k/debugfs_sta.h

Source group: `group-002731-05b32c2f3af9`
Grouped report: `Docs/researches/groups/group-002731-05b32c2f3af9_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath11k/debugfs_sta.h`

Purpose: small debugfs-station interface header declaring the per-station debugfs hooks and providing `CONFIG_ATH11K_DEBUGFS` stubs.

Important symbols/configuration:
- Public entry points: `ath11k_debugfs_sta_op_add()`, `ath11k_debugfs_sta_add_tx_stats()`, `ath11k_debugfs_sta_update_txcompl()`.
- Under `!CONFIG_ATH11K_DEBUGFS`, `ath11k_debugfs_sta_op_add` is defined as `NULL` and the stats helpers become empty inline stubs.

Dependencies:
- Includes mac80211 API plus ath11k `core.h` and `hal_tx.h`.
- Uses ath11k-specific station and per-peer TX status types.

Integration role:
- Lets the rest of ath11k call debugfs station helpers without sprinkling `#ifdef CONFIG_ATH11K_DEBUGFS` across call sites.
- The `NULL` macro for `ath11k_debugfs_sta_op_add` suggests callback-style registration elsewhere.

Risks:
- `#define ath11k_debugfs_sta_op_add NULL` is convenient but type-unsafe compared with a stub function; callers must treat it as an optional function pointer, not a normal callable symbol.
- Minimal surface means semantics are entirely in the `.c` file; this header is only a compile-time switchboard.

Study notes:
- This is an interface and config-gating file, not a logic file.
- When tracing per-station debugfs behavior, use this header only to find the public entry points and understand build-time elision.
