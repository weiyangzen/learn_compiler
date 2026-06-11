# Research: sources/bpf-next/drivers/net/wireless/broadcom/b43/phy_lp.c

Source group: `group-002774-0b86aa7233cd`
Grouped report: `Docs/researches/groups/group-002774-0b86aa7233cd_research.md`

## `sources/bpf-next/drivers/net/wireless/broadcom/b43/phy_lp.c`
Purpose: LP-PHY implementation for 802.11a/g low-power hardware, handling SPROM-derived power limits, baseband/radio init for radios 2062/2063, RC/IQ calibration, channel tuning, antenna, and partial TX power control.

Important symbols/configuration:
- SPROM/power ingestion: `lpphy_read_band_sprom`.
- Baseband/table init: `lpphy_table_init`, `lpphy_baseband_rev0_1_init`, `lpphy_baseband_rev2plus_init`, `lpphy_baseband_init`.
- Radio init/tuning: `lpphy_2062_init`, `lpphy_2063_init`, `lpphy_b2062_tune`, `lpphy_b2063_tune`, `lpphy_radio_init`.
- RC/IQ calibration: `lpphy_rev0_1_rc_calib`, `lpphy_rev2plus_rc_calib`, `lpphy_rx_iq_cal`, `lpphy_calibration`.
- TX power plumbing: `lpphy_set_tx_power_control`, `lpphy_tx_pctl_init_hw/sw`, `lpphy_set_tx_power_by_index`, `lpphy_pr41573_workaround`.
- Tone/sample helpers: `lpphy_start_tx_tone`, `lpphy_stop_tx_tone`, `lpphy_rx_iq_est`.
- Integration surface: `const struct b43_phy_operations b43_phyops_lp`.

Dependencies:
- Includes `main.h`, `phy_lp.h`, `phy_common.h`, `tables_lpphy.h`, plus `linux/cordic.h`.
- Uses SSB-only PMU/chipco helpers, LP table helpers, radio definitions for 2062/2063, and generic B43 PHY/radio/MMIO helpers.

Integration role:
- This is the LP PHY backend for SSB devices.
- It converts SPROM calibration/power metadata into live gain tables, channel-dependent radio programming, and TX/RX compensation state.
- Provides the most elaborate software calibration flow among the files shown.

Risks:
- Very calibration-heavy and hardware-sequence-sensitive; many routines assume exact timing and side effects.
- Large amounts of vendor-derived magic constants and table data with explicit SPEC/FIXME comments.
- Some power-control paths are incomplete or marked TODO; HW-vs-SW TX power support is not fully settled.
- Several workarounds preserve/restore lots of state (`PR41573`, RC calib), increasing regression risk.

Study notes:
- Follow `b43_lpphy_op_init` as the top-level narrative: SPROM -> baseband -> radio -> RC calib -> channel 7 -> TX power init -> calibration.
- Compare rev `<2` vs `>=2` branches early; LP code is effectively two implementations sharing one file.
- Channel tuning is table-driven; calibrations then refine analog/RX/TX behavior around that baseline.
