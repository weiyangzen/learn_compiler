# Research: sources/bpf-next/drivers/net/wireless/ath/ath5k/ani.c

Source group: `group-002745-93b4d31b5abd`
Grouped report: `Docs/researches/groups/group-002745-93b4d31b5abd_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath5k/ani.c`
Purpose: implements ath5k Adaptive Noise Immunity (ANI): parameter tuning, PHY-error accounting, interrupt/tasklet-driven calibration, and optional debug counter dumping.

Important symbols/configuration:
- Tuning primitives:
  - `ath5k_ani_set_noise_immunity_level()`
  - `ath5k_ani_set_spur_immunity_level()`
  - `ath5k_ani_set_firstep_level()`
  - `ath5k_ani_set_ofdm_weak_signal_detection()`
  - `ath5k_ani_set_cck_weak_signal_detection()`
- Main algorithm:
  - `ath5k_ani_raise_immunity()` and `ath5k_ani_lower_immunity()`
  - `ath5k_hw_ani_get_listen_time()`
  - `ath5k_ani_save_and_clear_phy_errors()`
  - `ath5k_ani_calibration()`
- Event ingestion:
  - `ath5k_ani_mib_intr()` for hardware PHY-error counter overflow interrupts
  - `ath5k_ani_phy_error_report()` fallback for older chips without counters.
- Initialization path:
  - `ath5k_ani_init()` configures initial levels and enables/disables PHY error counting or RX PHYERR filtering depending on hardware/mode.

Dependencies:
- Hardware register programming through `reg.h` macros and ath5k register helpers.
- State from `struct ath5k_hw`, including opmode, current band, channel, ANI state, and EWMA beacon RSSI.
- Cycle counter helpers via common ath infrastructure.

Integration role:
- Provides dynamic RF sensitivity management inside ath5k runtime, balancing interference rejection and weak-signal reception.
- Hooks into interrupt/tasklet and periodic calibration paths rather than acting as a standalone feature.

Risks:
- Hardware-specific threshold tables are intentionally sparse and partly inherited from older HAL behavior; comments admit uncertainty.
- Behavior depends strongly on beacon RSSI and opmode; tuning regressions would be hard to diagnose.
- Uses both interrupt-context fast paths and deferred tasklet calibration, so counter reset/order matters.
- Older hardware path counts PHY errors frame-by-frame, which changes load/behavior compared with counter-based hardware.

Study notes:
- Read with `ani.h`; the file is structured cleanly into parameter control, algorithm, interrupt handling, init, and debug.
- The key design idea is “raise immunity on excessive OFDM/CCK timing errors, lower it after sustained quiet listen time.”
