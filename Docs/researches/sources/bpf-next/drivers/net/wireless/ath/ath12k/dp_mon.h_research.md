# Research: sources/bpf-next/drivers/net/wireless/ath/ath12k/dp_mon.h

Source group: `group-002740-33113f192490`
Grouped report: `Docs/researches/groups/group-002740-33113f192490_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath12k/dp_mon.h`
- Purpose: public monitor-path declarations and small monitor-specific types/macros.
- Important symbols:
  - offsets: `ATH12K_MON_RX_DOT11_OFFSET`, `ATH12K_MON_RX_PKT_OFFSET`;
  - helpers: `ATH12K_LE32_DEC_ENC`, `ATH12K_LE64_DEC_ENC` for field translation;
  - enums for monitor mode and TX monitor parsing state: `dp_monitor_mode`, `dp_mon_tx_ppdu_info_type`, `dp_mon_tx_tlv_status`, `dp_mon_tx_medium_protection_type`;
  - structs: `dp_mon_packet_info`, `dp_mon_tx_ppdu_info`, monitor QoS header layouts.
- Dependencies: includes `core.h`; exposed APIs depend on `struct ath12k_base`, `ath12k_pdev_dp`, `hal_rx_mon_ppdu_info`, `sk_buff`, `napi_struct`.
- Integration role: header contract between monitor RX/TX parsing code and the wider datapath.
- Risks: mostly declarations, but the offset constants are ABI-like assumptions about monitor buffer layout and must stay aligned with HAL/firmware expectations.
- Study notes: use this header as the index for monitor entry points; the implementation of nearly all exported monitor RX helpers is in `dp_mon.c`.
