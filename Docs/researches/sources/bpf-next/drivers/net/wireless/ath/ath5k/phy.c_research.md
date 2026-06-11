# Research: sources/bpf-next/drivers/net/wireless/ath/ath5k/phy.c

Source group: `group-002748-c6ddf4853eb2`
Grouped report: `Docs/researches/groups/group-002748-c6ddf4853eb2_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath5k/phy.c`

- Purpose: main ATH5K PHY/RF control implementation. It owns channel programming, RF-bank setup, RF gain optimization, PHY calibrations, spur mitigation, antenna policy, and TX power-table generation/programming.
- Important symbols and flows:
  - Channel/radio helpers: `ath5k_hw_radio_revision()`, `ath5k_channel_ok()`, `ath5k_hw_channel()`, plus chip-specific synthesizer encoders `ath5k_hw_rf5110_channel()`, `ath5k_hw_rf5111_channel()`, `ath5k_hw_rf5112_channel()`, `ath5k_hw_rf2425_channel()`.
  - RF-bank mutation engine: `ath5k_hw_rfb_op()` is the central bitfield read/write helper over `ah->ah_rf_banks`; `ath5k_hw_rfregs_init()` selects per-radio RF register maps / init buffers and patches EEPROM-derived OB/DB/XPD/gain values before writing banks to hardware.
  - Calibration paths: `ath5k_hw_phy_calibrate()` dispatches RF5110 full calibration vs RF511x I/Q + noise-floor + optional gain-F probe; `ath5k_hw_update_noise_floor()` maintains a moving NF history and writes median NF back into `AR5K_PHY_NF`.
  - TX power pipeline: interpolation helpers feed `ath5k_setup_channel_powertable()`, which builds PCDAC/PDADC tables from EEPROM pier data, then `ath5k_hw_txpower()` writes per-channel tables and per-rate limits.
  - Reset/init entrypoint: `ath5k_hw_phy_init()` sequences fast-channel-switch handling, TX power setup, OFDM timing, RF gain init, RF bank writes, channel programming, AGC/NF/IQ calibration startup, and antenna restore.
- Dependencies/configuration:
  - Heavy use of register definitions/macros from `reg.h` and helper macros such as `AR5K_REG_WRITE_BITS`, `AR5K_REG_ENABLE_BITS`, `AR5K_REG_SM`.
  - Depends on EEPROM-derived calibration/state in `ah->ah_capabilities.cap_eeprom`, RF buffer metadata from `rfbuffer.h`, and gain ladders/tables from `rfgain.h`.
  - Behavior is strongly versioned by `ah->ah_version`, `ah->ah_radio`, `ah->ah_radio_5ghz_revision`, `ah->ah_phy_revision`, `ah->ah_bwmode`, and channel mode/band.
- Integration role: this is the hardware-facing half of radio bring-up. MAC queue code can only transmit reliably after this file has selected the channel, loaded RF/PHY tables, and calibrated gain/noise/power state.
- Risks:
  - Dense chipset/revision branching; small mistakes can silently affect only one radio family or bandwidth mode.
  - Many calculations use packed bitfields, half/quarter-dB units, bitswaps, and EEPROM back-mappings; unit confusion is an obvious maintenance hazard.
  - `ath5k_hw_rfregs_init()` unconditionally computes `g_step = &go->go_step[...]` even though `go` is only assigned for some radios in the visible code, so correct behavior relies on surrounding assumptions/state.
  - Fast channel switching skips most init and depends on RF bus grant plus existing state being valid.
- Study notes:
  - Read this file in four passes: channel setup, calibration, TX power, then `ath5k_hw_phy_init()`.
  - Track data ownership through `ah->ah_rf_banks`, `ah->ah_gain`, `ah->ah_nfcal_hist`, and `ah->ah_txpower`; those structs are the persistent state machines behind most helpers.
  - The comments are unusually valuable here; many algorithms are reverse-engineered and the prose often explains intent better than register names do.
