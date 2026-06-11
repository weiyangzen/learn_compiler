# Research: sources/bpf-next/drivers/net/wireless/ath/ath9k/ar9003_aic.c

Source group: `group-002755-89045006368c`
Grouped report: `Docs/researches/groups/group-002755-89045006368c_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath9k/ar9003_aic.c`
Purpose: implements AR9003 AIC calibration and runtime programming for Bluetooth/WLAN coexistence interference cancellation.

Important symbols/configuration:
- Lookup tables:
  - `com_att_db_table`: maps common attenuation steps in dB.
  - `aic_lin_table`: maps attenuation indices to linearized gain values.
- `ar9003_hw_is_aic_enabled()` is effectively hard-disabled: it returns `false` before checking `ATH_MCI_CONFIG_DISABLE_AIC`.
- Calibration helpers:
  - `ar9003_aic_find_valid()` finds nearest valid BT-channel calibration slot.
  - `ar9003_aic_find_index()` maps linear gain / common attenuation back into table indices.
  - `ar9003_aic_gain_table()` programs SRAM gain entries and BT coexistence gain-difference registers.
- Calibration flow:
  - `ar9003_aic_cal_start()` clears calibration SRAM, programs AIC control registers, enables BT reference signaling, and starts calibration.
  - `ar9003_aic_cal_continue()` polls completion, reads SRAM results, and either continues or finalizes.
  - `ar9003_aic_cal_post_process()` decodes SRAM bitfields, converts to signed linear gains, interpolates/extrapolates missing channels, then re-encodes sanitized SRAM entries.
  - `ar9003_aic_cal_done()` disables BT reference signal and sets final state.
- Runtime enable:
  - `ar9003_aic_start_normal()` writes processed SRAM into B1 and applies several hard-coded register values marked `FIXME`.

Dependencies/integration role:
- Depends on `hw.h`, `hw-ops.h`, `ar9003_mci.h`, `ar9003_phy.h`, `reg_aic.h`, and the public declarations/constants in `ar9003_aic.h`.
- Uses ath9k register macros heavily: `REG_READ/WRITE`, `REG_SET_BIT`, `REG_CLR_BIT`, `SM`, `MS`, `clamp`.
- Integrates with `ah->btcoex_hw.{mci,aic}` state and installs `priv_ops->is_aic_enabled` in `ar9003_hw_attach_aic_ops()`.

Risks:
- Dead/disabled feature path: AIC is compiled in but intentionally unreachable via `return false`.
- `ar9003_aic_cal_continue()` logs “after 40ms” but its polling loop is `10000 * 100us` = about 1 second.
- `ar9003_aic_start_normal()` contains raw register writes without symbolic names, which is brittle and hard to audit.
- Post-processing assumes table index math stays in bounds after interpolation and fixed attenuation selection; unexpected SRAM contents could still stress those assumptions.

Study notes:
- The core algorithm is “decode sparse per-channel calibration, fill gaps, then quantize back into hardware SRAM format”.
- Bank `B0` is used for setup/programming; `B1` is the calibration/result path actually read back.
- Because enablement is stubbed off, this is best read as dormant infrastructure rather than active driver behavior.
