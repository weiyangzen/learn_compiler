# Research: sources/bpf-next/drivers/net/wireless/ath/ath12k/hal.h

Source group: `group-002740-33113f192490`
Grouped report: `Docs/researches/groups/group-002740-33113f192490_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath12k/hal.h`
- Purpose: large HAL public interface: ring IDs/types, RX/TX enums, descriptor formats, SRNG structures/config, firmware-visible RX monitor metadata, and `hal_ops`.
- Important symbols:
  - topology/config enums: `hal_srng_ring_id`, `hal_ring_type`, `hal_srng_dir`, `hal_srng_mac_type`, `hal_rx_buf_return_buf_manager`;
  - RX metadata/model: `hal_rx_mon_ppdu_info`, `hal_rx_user_status`, `hal_rx_desc_data`, preamble/GI/BW/reception enums;
  - SRNG structures: `hal_srng`, `hal_srng_params`, `hal_srng_config`, `ath12k_hal`;
  - REO/TCL/WBM enums and structs: `ath12k_hal_reo_cmd`, `hal_wbm_*`, `hal_tcl_encap_type`, `hal_encrypt_type`;
  - `struct hal_ops`: chip-specific callbacks for descriptor extraction, SRNG config, REO/LUT programming, ring setup.
- Dependencies: includes `hw.h`, Linux types, mac80211 radiotap types.
- Integration role: core ABI between ath12k common code and per-chip HAL implementations, and also between HAL extraction and higher-level RX/monitor logic.
- Risks:
  - many constants are hardware ABI and cross-file assumptions; altering enum values or struct layouts would silently corrupt parsing;
  - `hal_rx_mon_ppdu_info` is especially central and wide, with nested user stats and radiotap/EHT state used by monitor code;
  - the same header mixes transport rings, RX/TX metadata, and hardware register abstractions, so semantic coupling is high.
- Study notes: for datapath research, the most relevant pieces are `hal_rx_desc_data`, `hal_rx_mon_ppdu_info`, `hal_srng`, and `hal_ops`.
