# Research: sources/bpf-next/drivers/net/wireless/ath/ath5k/base.c

Source group: `group-002746-d6bdfd0402b2`
Grouped report: `Docs/researches/groups/group-002746-d6bdfd0402b2_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath5k/base.c`
- Purpose: main driver runtime. It owns mac80211 registration, band/rate/channel exposure, DMA buffer lifecycle, TX/RX processing, beacon handling, interrupts, resets, calibration, and start/stop flows.
- Important symbols/configuration: module params `nohwcrypt`, `fastchanswitch`, and `no_hw_rfkill_switch`; static rate table `ath5k_rates`; channel setup helpers (`ath5k_setup_channels`, `ath5k_setup_bands`, `ath5k_setup_rate_idx`); DMA descriptor/buffer management (`ath5k_desc_alloc`, `ath5k_rxbuf_setup`, `ath5k_txbuf_setup`); RX/TX tasklets; beacon helpers (`ath5k_beacon_*`); IRQ handler `ath5k_intr`; lifecycle functions `ath5k_init_ah`, `ath5k_start`, `ath5k_stop`, `ath5k_reset`, `ath5k_deinit_ah`.
- Dependencies: tightly coupled to mac80211/cfg80211 (`ieee80211_*`, `wiphy`, vif iteration, tx status/rates), DMA APIs, IRQ/tasklet/workqueue APIs, Atheros common/regulatory helpers from `../ath.h` and `../regd.h`, and version-specific descriptor callbacks from `desc.c`.
- Integration role: this is the operational glue between Linux wireless stack and hardware-specific ath5k routines. `attach.c` prepares `ah`; `base.c` turns it into a live `ieee80211_hw` device and handles all steady-state traffic and resets.
- Risks: concurrency is complex across mutexes, spinlocks, tasklets, IRQ, and delayed work; `ath5k_start()` sets `ATH_STAT_STARTED` and queues `tx_complete_work` even if reset/startup failed; `ath5k_txbuf_setup()` appears to fill MRR series from `bf->rates[0..2]` even though series 0 is already programmed in the main descriptor, so retry-series indexing deserves verification; timestamp extension comment explicitly admits RX TSF extension may happen too late for 15-bit timestamps; many reset/beacon paths depend on hardware-specific timing and “magic” thresholds.
- Study notes: read in this order: `ath5k_init_ah()` -> `ath5k_init()` -> `ath5k_start()`/`ath5k_reset()` -> IRQ/tasklets -> TX/RX buffer helpers. That exposes the full control-flow from probe to packet completion.
