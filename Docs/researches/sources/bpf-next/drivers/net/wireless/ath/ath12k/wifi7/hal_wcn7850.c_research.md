# Research: sources/bpf-next/drivers/net/wireless/ath/ath12k/wifi7/hal_wcn7850.c

Source group: `group-002744-340014469737`
Grouped report: `Docs/researches/groups/group-002744-340014469737_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath12k/wifi7/hal_wcn7850.c`
- Purpose: WCN7850-specific HAL implementation covering SRNG topology, register addresses, RX descriptor parsing helpers, and the chip’s `hal_ops` table.
- Important symbols: `hw_srng_config_template`, `wcn7850_regs`, many `ath12k_hal_rx_desc_*_wcn7850()` accessors, `ath12k_hal_extract_rx_desc_data_wcn7850()`, `ath12k_hal_srng_create_config_wcn7850()`, `ath12k_hal_tcl_to_wbm_rbm_map_wcn7850`, `ath12k_hw_hal_params_wcn7850`, `hal_wcn7850_ops`.
- Dependencies: depends on descriptor masks from `hal_rx_desc.h`/`hal_rx.h`, shared HAL register macros, kernel allocation helpers, and many generic Wi-Fi 7 HAL helpers wired into `hal_ops`.
- Integration role: this is the chip adapter layer that makes generic ath12k Wi-Fi 7 code work on WCN7850 by supplying register offsets, ring layouts, descriptor accessors, and HAL behavior callbacks.
- Risks: `ath12k_hal_rx_desc_get_msdu_src_link_wcn7850()` hardcodes `0`, so multi-link source-link reporting is effectively unsupported here. `ath12k_hal_rx_desc_copy_end_tlv_wcn7850()` copies only `msdu_end`, assuming layout stability. SRNG config edits are fragile because both template values and runtime `reg_start/reg_size` overrides must stay coherent.
- Study notes: follow `hal_wcn7850_ops` to see what the rest of the driver expects from a chip HAL. `extract_rx_desc_data` is the best summary of which RX fields matter to the upper datapath.
