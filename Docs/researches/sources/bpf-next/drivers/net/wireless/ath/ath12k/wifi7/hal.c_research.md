# Research: sources/bpf-next/drivers/net/wireless/ath/ath12k/wifi7/hal.c

Source group: `group-002743-6699caecb232`
Grouped report: `Docs/researches/groups/group-002743-6699caecb232_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath12k/wifi7/hal.c`
- Purpose: Wi-Fi 7 HAL common implementation for ath12k. It selects per-chip `hal_ops`/register tables in `ath12k_wifi7_hal_init()`, programs SRNG rings, fills CE/WBM descriptors, sets up REO queue-LUT and cookie-conversion registers, and provides shared helpers reused by chip-specific ops tables.
- Important symbols/configuration: `ath12k_wifi7_hw_ver_map[]` binds `ab->hw_rev` to `hal_ops`, RX descriptor size, TCL→WBM RBM map, `hal_params`, and `ath12k_hw_regs`. Core ring bring-up lives in `ath12k_wifi7_hal_srng_dst_hw_init()` and `_src_hw_init()`. Shadow-register support is handled by `ath12k_wifi7_hal_srng_update_shadow_config()` plus `ath12k_wifi7_hal_set_umac_srng_ptr_addr()`. Cookie conversion is enabled in `ath12k_wifi7_hal_cc_config()`.
- Dependencies: relies on register/mask macros from `wifi7/hal.h`, descriptor layouts from `hal_desc.h`, SRNG state in `struct hal_srng`, MMIO accessors `ath12k_hif_read32/write32`, debug/warn helpers, and chip-specific ops/register tables from `hal_qcn9274.h`, `hal_wcn7850.h`, `hal_qcc2072.h`.
- Integration role: this is the common backend behind many `hal_ops` function pointers exposed by chip files. TX/RX datapath code can stay mostly chip-agnostic by calling `ab->hal.ops->...` while this file handles standard REO/TCL/CE/WBM programming patterns.
- Risks: `ath12k_wifi7_hal_init()` indexes `ath12k_wifi7_hw_ver_map[ab->hw_rev]` without a visible bounds/NULL check, so unsupported `hw_rev` depends on upstream validation. Register programming is highly order-sensitive; MSI, HP/TP shadowing, and head/tail initialization must match hardware expectations exactly. `ath12k_wifi7_hal_setup_link_idle_list()` has a non-obvious head/tail write sequence that is worth double-checking during bug hunts.
- Study notes: read this file top-down as “common HAL runtime,” then cross-reference each macro used here back into `wifi7/hal.h`, and finally inspect the per-SoC ops table to see which chips reuse these helpers unchanged.
