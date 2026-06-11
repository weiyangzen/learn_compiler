# Research: sources/bpf-next/drivers/net/wireless/ath/ath9k/ar9002_calib.c

Source group: `group-002753-ea22d9a36b78`
Grouped report: `Docs/researches/groups/group-002753-ea22d9a36b78_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath9k/ar9002_calib.c`
- Purpose: implements AR9002-family calibration lifecycle: initial AGC/offset calibration, periodic IQ/ADC calibrations, PA calibration, carrier-leakage calibration, noise-floor scheduling, and on-line temperature compensation.
- Important symbols:
  - `enum ar9002_cal_types` defines `ADC_GAIN_CAL`, `ADC_DC_CAL`, `IQ_MISMATCH_CAL`.
  - `ar9002_hw_setup_calibration()` programs `AR_PHY_CALMODE` and kicks `AR_PHY_TIMING_CTRL4_DO_CAL`.
  - `ar9002_hw_per_calibration()` manages sample collection, timeout handling, post-processing, and state transitions (`CAL_RUNNING`, `CAL_WAITING`, `CAL_DONE`).
  - Collect/postprocess pairs:
    - IQ: `ar9002_hw_iqcal_collect()` / `ar9002_hw_iqcalibrate()`
    - ADC gain: `ar9002_hw_adc_gaincal_collect()` / `ar9002_hw_adc_gaincal_calibrate()`
    - ADC DC: `ar9002_hw_adc_dccal_collect()` / `ar9002_hw_adc_dccal_calibrate()`
  - PA/calibration helpers: `ar9271_hw_pa_cal()`, `ar9285_hw_pa_cal()`, `ar9002_hw_pa_cal()`.
  - Carrier leakage helpers: `ar9285_hw_cl_cal()` and `ar9285_hw_clc()`.
  - OLC temperature compensation: `ar9287_hw_olc_temp_compensation()` and `ar9280_hw_olc_temp_compensation()`.
  - `ar9002_hw_init_cal()` sets up the calibration list and initial hardware state; `ar9002_hw_calibrate()` is the periodic runtime entrypoint.
  - Static `ath9k_percal_data` descriptors choose single-sample vs multi-sample behavior by chip generation.
- Dependencies: uses `ath_hw`, `ath9k_channel`, `ath9k_cal_list`, per-chip macros from `ar9002_phy.h`, EEPROM getters like `EEP_TEMPSENSE_SLOPE` and `EEP_TXGAIN_TYPE`, and generic helpers such as `ath9k_hw_wait`, `ath9k_hw_loadnf`, `ath9k_hw_start_nfcal`, `ath9k_hw_reset_calibration`.
- Integration role: `ar9002_hw_attach_calib_ops()` installs family-specific calibration hooks into both `priv_ops` and `ops->calibrate`; reset/init code calls `init_cal_settings` and `init_cal`, then periodic maintenance calls `calibrate`.
- Risks:
  - Calibration state is interleaved with NF calibration and “longcal” scheduling; missed flag transitions can stall or starve later calibrations.
  - Math is register/raw-count based with truncation and bit masking; zero divisors are partially guarded but still silicon-sensitive.
  - PA calibration rewrites many analog registers temporarily and depends on restoring original values correctly.
  - Timeout path resets to `CAL_WAITING`, so noisy environments can cause repeated retries instead of hard failure.
- Study notes: understand the queue model first: supported cals are inserted into a circular list, each calibration collects samples over time, then post-processes and marks a bit in `CalValid`.
