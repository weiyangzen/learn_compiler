# Research: sources/bpf-next/drivers/net/wireless/ath/ath10k/hw.h

Source group: `group-002723-387febb9334c`
Grouped report: `Docs/researches/groups/group-002723-387febb9334c_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath10k/hw.h`
Purpose: central hardware/firmware contract header for ath10k. It defines chip IDs, firmware file naming and versioning, register macros, capability enums, target constants, CE register schemas, runtime hardware parameter structures, and helper inlines used across the driver.

Important symbols/configuration:
- Identity/versioning: device IDs, chip revisions, firmware API file names, board file names, firmware IE types, WMI/HTT op versions.
- Capability enums: `ath10k_bus`, `ath10k_hw_rev`, `ath10k_hw_txrx_mode`, `ath10k_hw_cc_wraparound_type`, `ath10k_hw_refclk_speed`.
- Core structs: `ath10k_hw_regs`, `ath10k_hw_ce_*`, `ath10k_hw_values`, `ath10k_hw_clk_params`, `ath10k_hw_params`, `ath10k_hw_ops`.
- Runtime feature surface in `ath10k_hw_params`: decap alignment, RX descriptor ops, target_64bit, RX ring fill level, firmware download quirks, peer counts, tx stats behavior, SAR/restart/credit policies, etc.
- Inline dispatch helpers: `ath10k_tx_data_rssi_get_pad_bytes()` and `ath10k_is_rssi_enable()`.

Dependencies/integration:
- Includes `targaddrs.h` and is consumed broadly by RX/TX/CE/WMI/BMI/core code.
- The macros alias runtime-selected register tables via `ar->regs` and `ar->hw_values`, so most “constants” are actually per-chip indirections.
- `ATH10K_HW_TXRX_*` values match RX undecap logic in `htt_rx.c` and TX packet-type encoding in `htt_tx.c`.

Risks:
- Large ABI/configuration surface: many constants encode firmware assumptions, not just host-side preferences.
- Macro-heavy register access can obscure which values are compile-time versus per-device runtime fields.
- The `ath10k_hw_params` struct is a high-impact compatibility matrix; changing one field can alter behavior in many subsystems.
- `MISSING` placeholders and legacy macros suggest some paths rely on partial register-model compatibility.

Study notes:
- For architecture study, start with `ath10k_hw_params`; it is the main runtime capability bundle.
- Use this file to decode why `htt_rx.c` and `htt_tx.c` branch on target width, decap mode, PLL, continuous fragment descriptors, and firmware quirks.
