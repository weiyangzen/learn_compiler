# Research: sources/bpf-next/drivers/net/wireless/ath/ath9k/link.c

Source group: `group-002763-f1b1fb13675c`
Grouped report: `Docs/researches/groups/group-002763-f1b1fb13675c_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath9k/link.c`
Purpose: runtime health monitoring and calibration control. It watches for hung TX/RX/HW/PLL conditions, runs PAPRD calibration, and drives ANI/noise-floor survey maintenance.

Important symbols/configuration:
- Hang detection: `ath_tx_complete_check()`, `ath_hw_rx_inactive_check()`, `ath_hw_check()`, `ath_hw_check_work()`.
- PLL workaround: `ath_hw_pll_rx_hang_check()`, `ath_hw_pll_work()`.
- PAPRD: `ath_paprd_activate()`, `ath_paprd_send_frame()`, `ath_paprd_calibrate()`.
- ANI: `ath_ani_calibrate()`, `ath_start_ani()`, `ath_stop_ani()`, `ath_check_ani()`.
- Survey/statistics: `ath_update_survey_nf()`, `ath_update_survey_stats()`.

Dependencies:
- Workqueue/timer infrastructure.
- HW helpers such as `ath9k_hw_check_alive`, `ar9003_get_pll_sqsum_dvc`, PAPRD-specific `ar9003_*` routines, `ath9k_hw_calibrate`, ANI monitor/reset-valid checks.
- mac80211 scheduling via `ieee80211_queue_delayed_work()` / `ieee80211_queue_work()`.

Integration role:
- Acts as the periodic liveness/calibration layer scheduled from `main.c` restart/start paths.
- Feeds survey data used by cfg80211/mac80211 and powers decisions like channel quality reporting.
- PAPRD calibration depends on active TX path and writes back per-chain calibration tables into hardware.

Risks:
- `ath_hw_pll_rx_hang_check()` uses a function-static `count`; if multiple devices share the module, this state is global, not per-device.
- PAPRD training allocates and reuses a synthetic skb, then waits for completion; timeout or partial per-chain failure can leave calibration incomplete.
- ANI timer path mixes PM state, calibration, survey, and reset scheduling; ordering bugs can cause repeated resets or stale survey counters.

Study notes:
- Follow how `common->ani.*` timers are initialized in `init.c`.
- Survey counters are only meaningful after `ath_hw_cycle_counters_update()`; compare with `recv.c` and `main.c` powersave transitions.
- PAPRD is tightly coupled to AR9003-class hardware helpers, so treat it as chipset-specific.
