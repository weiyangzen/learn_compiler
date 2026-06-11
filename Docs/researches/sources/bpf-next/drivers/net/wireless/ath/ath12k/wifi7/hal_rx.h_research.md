# Research: sources/bpf-next/drivers/net/wireless/ath/ath12k/wifi7/hal_rx.h

Source group: `group-002744-340014469737`
Grouped report: `Docs/researches/groups/group-002744-340014469737_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath12k/wifi7/hal_rx.h`
- Purpose: central Wi-Fi 7 RX HAL contract for ath12k, defining REO/WBM release metadata, RX/monitor TLV layouts, PHY header field masks, EHT/HE radiotap-related constants, RU encoding helpers, and RX/REO helper prototypes.
- Important symbols: `struct hal_rx_wbm_rel_info`, `struct hal_rx_ppdu_*`, `struct hal_rx_mpdu_start`, `struct hal_rx_msdu_end`, `struct hal_receive_user_info`, EHT signal structs/unions, `HAL_RX_MPDU_ERR_*`, RU composition macros like `HAL_RU()` and predefined MRU combinations.
- Dependencies: includes `hal_desc.h`; relies on kernel bitfield helpers (`GENMASK`, `BIT`, `le32_get_bits`), endian types, and external ath12k core/DP/HAL structs referenced in function prototypes.
- Integration role: this header is the descriptor ABI surface used by chip-specific HAL code and RX datapath parsing; the exported functions are the bridge from raw REO/WBM/ring descriptors into ath12k DP state.
- Risks: heavily layout-sensitive `__packed` structs with no visible compile-time size checks; several bitfield definitions deserve scrutiny, especially overlapping-looking masks in some EHT/HE sections and the obvious `GNEMASK_ULL` typo in `HAL_RX_EHT_SIG_OFDMA_EB2_MCS`, which would break use sites.
- Study notes: treat this as the RX descriptor/spec mirror. The top half is mostly parser masks; the bottom half shifts into Wi-Fi 7 EHT/RU encoding and public helper APIs.
