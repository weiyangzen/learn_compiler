# Research: sources/bpf-next/drivers/net/wireless/ath/ath9k/main.c

Source group: `group-002763-f1b1fb13675c`
Grouped report: `Docs/researches/groups/group-002763-f1b1fb13675c_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath9k/main.c`
Purpose: main runtime control plane and mac80211 ops implementation. It handles start/stop/reset, interrupts/tasklets, powersave transitions, vif/station/key management, TX queue configuration, scanning/channel-context behavior, TSF, surveys, antenna control, and the `ath9k_ops` registration table.

Important symbols/configuration:
- Powersave helpers: `ath9k_ps_wakeup()`, `ath9k_ps_restore()`, `ath_ps_full_sleep()`.
- Reset flow: `ath_prepare_reset()`, `ath_complete_reset()`, `ath_reset_internal()`, `ath_reset()`, `ath9k_queue_reset()`, `ath_reset_work()`.
- ISR/tasklet: `ath_isr()`, `ath9k_tasklet()`.
- mac80211 callbacks: `ath9k_start`, `ath9k_stop`, `ath9k_tx`, `ath9k_add_interface`, `ath9k_config`, `ath9k_set_key`, `ath9k_bss_info_changed`, `ath9k_ampdu_action`, `ath9k_flush`, etc.
- Channel-context-specific machinery under `CONFIG_ATH9K_CHANNEL_CONTEXT`, including `ath9k_fill_chanctx_ops()`.

Dependencies:
- mac80211 lifecycle and callback APIs.
- Nearly every ath9k subsystem: RX/TX paths, beaconing, BT coexistence, MCI, P2P, ANI, channel context scheduler, crypto/key cache, regulatory/power control.
- Low-level MAC/HW helpers from `mac.c` and other hardware files.

Integration role:
- This is the glue between mac80211 and ath9k internals.
- It coordinates power, interrupt masking, tasklets, workqueues, channel state, and per-vif/per-sta bookkeeping.
- The exported `struct ieee80211_ops ath9k_ops` is the driver’s primary integration contract with mac80211.

Risks:
- Concurrency is complex: `sc->mutex`, `sc_pcu_lock`, `intr_lock`, `sc_pm_lock`, `chan_lock`, IRQ disable/enable, tasklets, and workqueues all interact.
- Key deletion is deferred via `pending_del_keymap`; correctness depends on TX queue inspection and flush behavior.
- Reset paths must preserve/restage TSF, beacon state, ANI, RX/TX engines, and interrupts in the right order.
- Channel-context/offchannel code adds many state transitions; bugs there can stall MCC, ROC, or scan behavior.

Study notes:
- Read in phases: powersave/reset/ISR first, then mac80211 ops, then channel-context block.
- `ath9k_calculate_summary_state()` is the central recomputation point for opmode, BSSID mask, beaconing, TSFOOR usage, and primary STA selection.
- `ath9k_flush()` has different behavior in single-channel vs MCC mode; that matters for key teardown and stop paths.
