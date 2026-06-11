# Research: sources/bpf-next/drivers/net/wireless/ath/ath12k/wifi7/dp_mon.c

Source group: `group-002742-bee3e9afc54f`
Grouped report: `Docs/researches/groups/group-002742-bee3e9afc54f_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath12k/wifi7/dp_mon.c`
- Purpose: Wi-Fi 7 monitor-mode/status parsing engine for RX and TX, including PHY TLV parsing, radiotap/EHT metadata construction, and monitor buffer/ring delivery.
- Important symbols/config: major parser entrypoints are `ath12k_wifi7_dp_mon_rx_parse_status_tlv()`, `ath12k_wifi7_dp_mon_tx_parse_mon_status()`, `ath12k_wifi7_dp_mon_srng_process()`, and `ath12k_wifi7_dp_mon_process_ring()`. The file contains extensive HE/EHT/U-SIG/RU parsing helpers, dummy frame generation for TX monitor (`CTS`, `RTS`, QoS null, ACK), and destination/status ring coordination logic.
- Dependencies: HAL TLV schemas, radiotap/EHT bitfield macros, monitor data structs, SKB/DMA/ring helpers, peer lookup, and generic ath12k monitor delivery functions such as `ath12k_dp_mon_update_radiotap()` and `ath12k_dp_mon_rx_deliver_msdu()`.
- Integration role: converts raw monitor/status TLVs from Wi-Fi 7 hardware into mac80211-visible monitor frames and peer statistics. It supports both RXDMA1-enabled paths and legacy destination/status-ring coordination paths.
- Risks: this file is heavy on bitfield decoding and stateful PPDU aggregation, so off-by-one and field-mapping errors are plausible. Visible suspicious spots include:
  - RU index for `ru_start_index_80_3` is read from `rx_usr_info->info2` with a `HAL_RX_USR_INFO3_*` macro, unlike the other 80 MHz segments.
  - `HAL_RX_MPDU_START` case reads `mpdu_start->info1` then extracts `HAL_RX_MPDU_START_INFO2_MPDU_LEN`, suggesting a possible register/field mismatch.
  - `HAL_TX_MPDU_START` allocates `mon_mpdu` into a local variable but does not obviously store it back into `tx_ppdu_info->tx_mon_mpdu`.
- Study notes: this is the densest protocol-decoding file in the subset. A practical reading strategy is: first follow the ring processors, then the TLV switch statements, then the EHT/U-SIG helpers only as needed.
