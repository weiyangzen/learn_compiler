# Research: sources/bpf-next/drivers/net/wireless/ath/ath11k/dp.h

Source group: `group-002731-05b32c2f3af9`
Grouped report: `Docs/researches/groups/group-002731-05b32c2f3af9_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath11k/dp.h`

Purpose: shared datapath and HTT interface header for ath11k. It defines DP object layouts, ring sizes/constants, descriptor bookkeeping, HTT H2T/T2H message formats, TLV/bitfield macros, and public DP function prototypes.

Important symbols/configuration:
- DP runtime structures: `dp_rx_tid`, `dp_reo_cmd`, `dp_srng`, `dp_rxdma_ring`, `dp_tx_ring`, `ath11k_mon_data`, `ath11k_pdev_dp`, `ath11k_hp_update_timer`, `ath11k_dp`.
- Ring sizing and topology constants (`DP_TCL_*`, `DP_REO_*`, `DP_RXDMA_*`, `DP_LINK_DESC_*`, `MAX_RXDMA_PER_PDEV`, `DP_TCL_NUM_RING_MAX`).
- HTT transmit metadata macros: `HTT_TCL_META_DATA_*`.
- HTT SRNG setup ABI: `enum htt_h2t_msg_type`, `enum htt_srng_ring_type`, `enum htt_srng_ring_id`, `struct htt_srng_setup_cmd`, associated bit masks.
- HTT PPDU stats ABI: `struct htt_ppdu_stats_*`, tag enums, user-rate helpers.
- HTT RX ring selection/full monitor configuration ABI: `struct htt_rx_ring_selection_cfg_cmd`, filter flag enums/macros, `struct htt_rx_full_monitor_mode_cfg_cmd`.
- HTT extended stats ABI: `struct htt_ext_stats_cfg_cmd`, `struct ath11k_htt_extd_stats_msg`, peer-info request defaults, `struct htt_ext_stats_cfg_params`.
- `ath11k_dp_get_mac_addr()` handles endianness-sensitive extraction from HTT packed MAC fields.

Dependencies:
- Includes `hal_rx.h`; assumes many HAL/ath11k core types are already known.
- Uses kernel macros and networking constants such as `ETH_ALEN`, `GENMASK`, `BIT`, timers, lists, DMA addresses, and skb headers.

Integration role:
- Central contract header between datapath implementation, HTT parser/builders, monitor mode, packet logging, and debug/statistics features.
- `debugfs_htt_stats.h` depends on `struct htt_mac_addr`; `debugfs_sta.c` uses HTT stats request defaults and peer-reset flags defined here.
- The prototypes expose the operational surface implemented in `dp.c`.

Risks:
- This mixes internal software state structs with firmware ABI structs; consumers must keep the distinction clear.
- Many bitfield macros are reused across code paths; using the wrong mask on the wrong word is easy.
- There is a duplicated definition of `HTT_TX_WBM_COMP_INFO0_REINJECT_REASON`, which is harmless if identical but indicates header-maintenance fragility.
- Ring counts and sizes are compile-time tuned; mismatches with hardware params or firmware expectations would surface as runtime corruption.
- Packed HTT structs require strict layout discipline across architectures.

Study notes:
- Treat the file as two halves: DP software model first, then HTT protocol definitions.
- The large comment blocks above HTT command structs are the most valuable part for understanding wire format and host/target responsibilities.
- When following code in `dp.c`, keep this header open for constant meanings, object fields, and message layout.
