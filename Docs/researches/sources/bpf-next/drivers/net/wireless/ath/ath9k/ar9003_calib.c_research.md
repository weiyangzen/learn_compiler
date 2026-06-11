# Research: sources/bpf-next/drivers/net/wireless/ath/ath9k/ar9003_calib.c

Source group: `group-002755-89045006368c`
Grouped report: `Docs/researches/groups/group-002755-89045006368c_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath9k/ar9003_calib.c`
Purpose: calibration engine for AR9003-family PHY/RF, covering periodic IQ mismatch calibration plus bring-up-time AGC, TX IQ, carrier-leak, RTT, peak-detector, and AR9550-specific OSDAC handling.

Important symbols/configuration:
- `struct coeff` stores per-chain/per-measurement magnitude/phase correction candidates and final IQ coefficients.
- `enum ar9003_cal_types` currently exposes only `IQ_MISMATCH_CAL`.
- Generic calibration framework:
  - `ar9003_hw_setup_calibration()`
  - `ar9003_hw_per_calibration()`
  - `ar9003_hw_calibrate()`
- RX IQ mismatch path:
  - `ar9003_hw_iqcal_collect()` accumulates measurement registers.
  - `ar9003_hw_iqcalibrate()` computes and writes RX IQ correction fields.
  - `iq_cal_single_sample` defines the per-cal descriptor.
- TX IQ / loopback math:
  - `ar9003_hw_solve_iq_cal()`, `ar9003_hw_find_mag_approx()`, `ar9003_hw_calc_iq_corr()`
  - `ar9003_hw_tx_iq_cal_post_proc()` reads channel-info memory, computes coeffs, and writes correction tables.
  - `ar9003_hw_tx_iq_cal_reload()` restores cached coefficients.
- Robustness filters:
  - `ar9003_hw_detect_outlier()` removes one extreme magnitude/phase sample.
  - `ar955x_tx_iq_cal_median()` uses median-of-3 behavior on AR9550.
- AGC / analog support:
  - `ar9003_hw_dynamic_osdac_selection()` iteratively adjusts per-chain OSDAC based on DC offset windows.
  - `ar9003_hw_manual_peak_cal()` manually calibrates peak detect thresholds.
  - `ar9003_hw_cl_cal_post_proc()` handles carrier-leak table reuse/save.
- Init flows split by hardware family:
  - `ar9003_hw_init_cal_pcoem()` for PCOEM chips, with RTT/MCI reuse logic.
  - `ar9003_hw_init_cal_soc()` for SoC family, with AR9550 special handling.
  - `ar9003_hw_init_cal_common()` resets the per-cal linked list.
  - `ar9003_hw_attach_calib_ops()` wires ops.

Dependencies/integration role:
- Depends on `hw.h`, `hw-ops.h`, `ar9003_phy.h`, `ar9003_rtt.h`, `ar9003_mci.h`.
- Integrates with `ath9k_hw_cal_data`, `ath9k_cal_list`, channel objects, chip revision macros (`AR_SREV_*`), MCI coexistence, RTT state, and RF/baseband register space.
- This file is the central calibration policy/mechanics layer for AR9003 attach/reset flows.

Risks:
- Many chip-specific branches and “magic” thresholds (`MAX_MAG_DELTA`, `MAX_PHS_DELTA`, `OFF_UPPER_LT`, `DELPT`) make behavior sensitive to revision selection.
- `ar9003_hw_tx_iq_cal_post_proc()` uses a `static struct coeff coeff`, which creates shared mutable state across invocations/devices.
- Several paths bail out on divide-by-zero or timeout after partially manipulating hardware state.
- Calibration reuse via `cal_flags` is performance-friendly but can hide stale state if invalidation is wrong.

Study notes:
- There are two layers here: a small periodic-calibration framework, and a much larger reset/bring-up calibration pipeline.
- AR9550 is the major special case: repeated AGC/TXIQ passes, median filtering, dynamic OSDAC selection.
- Half/quarter-rate channels intentionally skip TX IQ work.
- When studying control flow, start from `ar9003_hw_attach_calib_ops()`, then compare `init_cal_pcoem()` versus `init_cal_soc()`.
