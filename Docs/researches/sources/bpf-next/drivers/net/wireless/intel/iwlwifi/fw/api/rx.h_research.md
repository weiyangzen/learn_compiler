# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/fw/api/rx.h

Source group: `group-002806-3177545d8fc6`
Grouped report: `Docs/researches/groups/group-002806-3177545d8fc6_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/fw/api/rx.h`
- Purpose: firmware/driver RX ABI surface for multiple hardware generations, covering pre-9000 PHY headers, 9000+ MPDU descriptors, no-data notifications, BAR/frame-release, RSS config, RXQ sync, reorder/window status, beacon-filter notifications, and air-sniffer metadata.
- Important symbols/config: `struct iwl_rx_phy_info` and `enum iwl_rx_phy_flags` define old RX PHY metadata; `struct iwl_rx_mpdu_desc` with `v1`/`v3` tails is the core newer RX descriptor; `enum iwl_rx_mpdu_status`, `iwl_rx_mpdu_reorder_data`, and TSF-overload `phy_data*` enums encode per-packet status and HE/EHT/UHR PHY details; `IWL_RX_DESC_SIZE_V1` and many `_API_S_VER_*` comments mark versioned wire layouts.
- Dependencies/integration: depends on kernel endian types, `BIT()`, `offsetofend()`, `ETH_ALEN`, and rate/mac constants defined elsewhere; consumed by RX path, checksum offload handling, reorder logic, RSS setup, monitor/sniffer paths, and scan/beacon-related notifications.
- Risks: heavy union/overlay use means parsing must key off API version and status bits first; several bits are intentionally overloaded (`BIT(7)` replay vs TTAK, TSF vs `phy_data*`, `filter_match` vs `rss_hash` ordering changes); all structs are `__packed`, so any host-side layout assumption or missed endianness conversion is ABI-breaking.
- Study notes: read in layers: old `iwl_rx_phy_info`, then common `iwl_rx_mpdu_desc`, then generation-specific `phy_data*` expansions; keep a separate map for “data RX”, “no-data RX”, and “sniffer RX”; the HE/EHT/UHR signal unions are effectively DSP raw-vector decoders, not generic 802.11 abstractions.
