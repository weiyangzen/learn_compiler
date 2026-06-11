# Research: sources/bpf-next/drivers/net/wireless/realtek/rtw88/main.c

Source group: `group-002882-d97f52f08d16`
Grouped report: `Docs/researches/groups/group-002882-d97f52f08d16_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtw88/main.c`
- Purpose: core `rtw88` driver orchestration for mac80211-facing device lifecycle, station/vif bookkeeping, firmware loading/dump/recovery, watchdog-driven maintenance, channel state updates, and hardware registration.
- Important globals/config: module params `rtw_disable_lps_deep_mode`, `rtw_bf_support`, `rtw_debug_mask`, and global `rtw_edcca_enabled`; static 2.4/5 GHz channel tables, rate table, and an 8822C-only iface combination limiting STA+AP to one channel.
- Key symbols:
  - `rtw_watch_dog_work()` is the periodic control loop: reschedules itself, updates throughput EWMA, toggles busy-traffic flag/coexistence notifications, runs PHY/coex dynamic mechanisms, checks beacon loss, and decides whether to enter LPS.
  - `rtw_sta_add()/rtw_sta_remove()` assign/release `mac_id`, init per-sta TXQs and RA work, and inform firmware about media status.
  - Firmware crash handling is centered on `rtw_fwcd_prep()/rtw_fwcd_next()/rtw_fwcd_dump()` plus `__fw_recovery_work()`, which collects crash logs, emits a devcoredump, tears down keys/STAs/VIFs, enters IPS, and restarts hardware.
  - Channel/radio state flows through `rtw_get_channel_params()`, `rtw_update_channel()`, `rtw_set_channel()`, and `rtw_chip_prepare_tx()`.
  - Rate adaptation state is recomputed in `rtw_update_sta_info()`, which derives RA mask, STBC/LDPC/SGI/VHT flags, and `rate_id` from station capabilities, efuse NSS, current band, RSSI gating, and optional cfg80211 bitrate masks.
  - Init/start/stop path is split across `rtw_core_init()`, `rtw_power_on()`, `rtw_core_start()`, `rtw_core_stop()`, `rtw_core_deinit()`, `rtw_register_hw()`, and `rtw_unregister_hw()`.
- Dependencies/integration: heavily depends on `fw`, `mac`, `phy`, `ps`, `coex`, `sec`, `tx`, `regd`, `efuse`, `sar`, `sdio`, `led`; publishes many helpers via `EXPORT_SYMBOL` for bus/chip-specific code.
- Risks:
  - `rtw_core_stop()` intentionally unlocks and re-locks `rtwdev->mutex` around work cancellation; callers must already hold the mutex and preserve lock ordering assumptions.
  - Watchdog/LPS decisions depend on shared counters reset every period; timing-sensitive regressions can affect power save entry or coexistence behavior.
  - Firmware recovery clears runtime state aggressively; any future per-vif or per-sta allocations not included in reset iterators risk leaks or stale hardware programming.
  - Channel-to-SAR mapping has a fallback warning path; unexpected center channels degrade to `RTW_SAR_BAND_0`.
- Study notes: this file is the control-plane hub. For behavior tracing, follow `rtw_core_init` -> firmware load -> `rtw_chip_info_setup` -> `rtw_core_start` -> watchdog -> `rtw_update_sta_info` / `rtw_set_channel` / recovery paths.
