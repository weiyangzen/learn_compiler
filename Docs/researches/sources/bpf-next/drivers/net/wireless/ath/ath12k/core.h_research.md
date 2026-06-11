# Research: sources/bpf-next/drivers/net/wireless/ath/ath12k/core.h

Source group: `group-002738-15c2b21ce464`
Grouped report: `Docs/researches/groups/group-002738-15c2b21ce464_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath12k/core.h`
- Purpose: central ath12k data model and cross-module inline helpers/constants.
- Important symbols/config:
  - Major top-level structs: `ath12k_base`, `ath12k`, `ath12k_hw`, `ath12k_hw_group`, `ath12k_pdev`, `ath12k_vif`, `ath12k_sta`, `ath12k_board_data`, `ath12k_fw_stats*`.
  - Transport metadata: `ath12k_skb_cb`, `ath12k_skb_rxcb`, `ATH12K_SKB_CB()`, `ATH12K_SKB_RXCB()`.
  - State enums: firmware mode, hardware state, scan state, group/dev flags, BDF search mode, crypto mode.
  - Timeouts/limits: reset timeouts, MLO peer caps, channel frequency bounds, management queue caps.
  - Helper mappings: `ath12k_tid_to_ac()`, `ath12k_core_create_firmware_path()`, bus/string/device-group accessors.
- Dependencies:
  - Includes almost every major ath12k header plus kernel/mac80211 types.
  - Many structure fields embed types from WMI/QMI/HAL/DP/thermal/debug/coredump.
- Integration role: this is the shared schema tying all ath12k subsystems together. Most C files in this subset rely on these structure layouts and inline conversions.
- Risks:
  - Structure size/layout is critical for driver-private storage in mac80211 (`drv_priv`) and for flexible-array patterns.
  - Some comments note invariants rather than enforcing them, e.g. `ab->dp` validity or `ath12k_vif.chanctx` FIXME.
  - Many flags/completions/waitqueues mean state transitions depend heavily on consistent use across files.
- Study notes:
  - Start by understanding `ath12k_base` versus `ath12k` versus `ath12k_hw_group`.
  - `ath12k_base` owns device-global transport/firmware state; `ath12k` is per-radio/mac80211-facing state; `ath12k_hw_group` is multi-device aggregation.
