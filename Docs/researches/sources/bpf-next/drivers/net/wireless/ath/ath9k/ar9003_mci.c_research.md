# Research: sources/bpf-next/drivers/net/wireless/ath/ath9k/ar9003_mci.c

Source group: `group-002757-0263cfbacc03`
Grouped report: `Docs/researches/groups/group-002757-0263cfbacc03_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath9k/ar9003_mci.c`
- Purpose: implements the AR9003 MCI Bluetooth/WLAN coexistence control path: link bring-up, message TX/RX, interrupt harvesting, calibration handshakes, 2.4/5 GHz switching, sleep/wake, and recovery.
- Important symbols: `ar9003_mci_send_message()` is the core TX routine; `ar9003_mci_wait_for_interrupt()` and `ar9003_mci_wait_for_gpm()` are the polling/synchronization primitives; `ar9003_mci_reset()`, `ar9003_mci_prep_interface()`, `ar9003_mci_start_reset()`, `ar9003_mci_end_reset()`, and `ar9003_mci_state()` form the main state machine. Internal `mci` fields such as `ready`, `bt_state`, `gpm_idx`, `query_bt`, `need_flush_btinfo`, `update_2g5g`, `unhalt_bt_gpm`, `halted_bt_gpm`, and cached interrupt fields drive behavior.
- Dependencies: register and protocol definitions from `ar9003_mci.h`/`ar9003_phy.h`, generic register helpers (`REG_*`), common logging, calibration helpers like `ath9k_hw_init_cal()`, and optional AIC hooks (`ar9003_aic_*`). Exported entry points are consumed by the wider ath9k HW layer.
- Integration role: this is the active implementation behind the MCI API. It programs DMA/GPM buffers, handles remote reset and wakeup exchange with BT, translates coexistence GPM messages, queues unsent coexistence commands when BT/MCI is unavailable, and exposes interrupt snapshots and state services to higher layers.
- Risks: logic is timing-sensitive and register-order-sensitive, with many fixed `udelay()` and hardcoded timeouts; interrupt reentry is manually avoided by disabling MCI interrupts around reset/calibration; many paths treat `0xdeadbeef` as dead hardware; GPM queueing only tracks selected coexistence messages, so lost transient control messages are possible; `ar9003_mci_state()` only implements a subset of the state enum visible in the header.
- Study notes: trace the lifecycle `ar9003_mci_setup()` -> `ar9003_mci_reset()` -> `ar9003_mci_prep_interface()` first, then follow `ar9003_mci_send_message()`/`ar9003_mci_wait_for_gpm()` and the 2G/5G transition helper `ar9003_mci_2g5g_switch()` to understand normal coexistence flow.
