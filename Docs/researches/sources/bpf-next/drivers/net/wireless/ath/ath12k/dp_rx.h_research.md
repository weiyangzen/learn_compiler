# Research: sources/bpf-next/drivers/net/wireless/ath/ath12k/dp_rx.h

Source group: `group-002740-33113f192490`
Grouped report: `Docs/researches/groups/group-002740-33113f192490_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath12k/dp_rx.h`
- Purpose: RX datapath declarations, inline HAL wrappers, and RX data structure definitions.
- Important symbols:
  - decap enum: `ath12k_dp_rx_decap_type`;
  - reorder/fragment state: `ath12k_dp_rx_tid`, `ath12k_dp_rx_tid_rxq`, `ath12k_dp_rx_reo_cache_flush_elem`, `dp_reo_update_rx_queue_elem`, `ath12k_dp_rx_reo_cmd`;
  - constants: `DP_MAX_NWIFI_HDR_LEN`, fragment timeout, REO desc cleanup thresholds;
  - inline translators/wrappers: `ath12k_he_gi_to_nl80211_he_gi()`, fragment number helpers, RX desc accessor wrappers, `ath12k_dp_extract_rx_desc_data()`.
- Dependencies: `core.h`, `debug.h`, HAL structures from transitive includes.
- Integration role: common RX contract used by `dp_rx.c`, `dp_mon.c`, and peer code.
- Risks: the inline wrappers encode assumptions about descriptor layout and must stay aligned with `hal_ops`; `DP_MAX_NWIFI_HDR_LEN` is a validation bound that affects safety in undecap.
- Study notes: this header is the quickest place to see what RX metadata is extracted from HAL versus derived later in software.
