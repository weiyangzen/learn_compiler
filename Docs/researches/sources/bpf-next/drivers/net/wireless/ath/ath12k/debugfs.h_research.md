# Research: sources/bpf-next/drivers/net/wireless/ath/ath12k/debugfs.h

Source group: `group-002738-15c2b21ce464`
Grouped report: `Docs/researches/groups/group-002738-15c2b21ce464_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath12k/debugfs.h`
- Purpose: debugfs API declarations plus TPC/debug constants when `CONFIG_ATH12K_DEBUGFS` is enabled.
- Important symbols/config:
  - Public registration helpers and inline accessors `ath12k_debugfs_is_extd_rx_stats_enabled()` / `ath12k_debugfs_rx_filter()`.
  - TPC-related constants: rate counts, NSS counts, buffer sizes, invalid/max power sentinels, `MODULATION_LIMIT`.
  - Enums: `wmi_tpc_pream_bw`, `ath12k_debug_tpc_stats_ctl_mode`, `ath12k_debug_tpc_stats_support_modes`.
  - Disabled-build stubs.
- Dependencies: references debug fields in `struct ath12k`, WMI enums, kernel `HZ`.
- Integration role: compile-time interface between generic driver code and optional debugfs feature set.
- Risks:
  - This header embeds policy constants used by nontrivial formatting logic in `debugfs.c`; mismatches with firmware semantics would skew displayed TPC values.
  - `TPC_STATS_WAIT_TIME` is defined twice identically; harmless here but a maintenance smell.
- Study notes: most of the TPC matrix semantics live in this header’s enums/constants, not just in the C implementation.
