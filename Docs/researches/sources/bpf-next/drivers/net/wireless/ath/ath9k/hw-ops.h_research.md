# Research: sources/bpf-next/drivers/net/wireless/ath/ath9k/hw-ops.h

Source group: `group-002762-2abde67ff459`
Grouped report: `Docs/researches/groups/group-002762-2abde67ff459_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath9k/hw-ops.h`
Purpose: thin inline wrapper layer over `ath_hw.ops` and `ath_hw.private_ops`. It gives the rest of the driver family a stable call surface while hiding hardware-family-specific callback tables.

- Important symbols/config:
  - Public-ish wrappers: `ath9k_hw_rxena()`, `ath9k_hw_calibrate()`, `ath9k_hw_getisr()`, `ath9k_hw_set_txdesc()`, `ath9k_hw_txprocdesc()`, `ath9k_hw_get_duration()`.
  - Private-op wrappers for PHY/reset/calibration internals: `ath9k_hw_rf_set_freq()`, `ath9k_hw_process_ini()`, `ath9k_hw_init_bb()`, `ath9k_hw_set_delta_slope()`, `ath9k_hw_init_cal()`, `ath9k_hw_fast_chan_change()`, `ath9k_hw_set_radar_params()`, `ath9k_hw_ani_cache_ini_regs()`.
  - Optional feature wrappers are guarded, especially BT coexistence/AIC helpers.

- Dependencies/integration:
  - All wrappers depend on callback tables populated during attach in `hw.c` (`ar9002_hw_attach_ops()`, `ar9003_hw_attach_ops()`).
  - Used heavily by `hw.c` to keep reset/channel/ANI code generic across chip families.

- Risks/study notes:
  - Some wrappers null-check optional callbacks; others assume presence. When tracing a crash path, distinguish mandatory vs optional hooks.
  - This header is central for understanding how `ath9k_hw_reset()` in `hw.c` delegates per-family behavior without visible direct calls.
