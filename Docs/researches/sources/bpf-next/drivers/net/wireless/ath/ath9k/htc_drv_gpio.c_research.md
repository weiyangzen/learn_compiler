# Research: sources/bpf-next/drivers/net/wireless/ath/ath9k/htc_drv_gpio.c

Source group: `group-002761-b5a0196ee9af`
Grouped report: `Docs/researches/groups/group-002761-b5a0196ee9af_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath9k/htc_drv_gpio.c`
- Purpose: HTC-specific GPIO-adjacent support: 3-wire Bluetooth coexistence workqueues, LED control, and rfkill polling.
- Important symbols: BTCOEX work handlers `ath_btcoex_period_work` and `ath_btcoex_duty_cycle_work`, lifecycle helpers `ath9k_htc_init_btcoex`, `ath9k_htc_start_btcoex`, `ath9k_htc_stop_btcoex`; LED helpers `ath9k_configure_leds`, `ath9k_init_leds`, `ath9k_deinit_leds`, `ath9k_led_work`; rfkill helpers `ath_is_rfkill_set`, `ath9k_htc_rfkill_poll_state`, `ath9k_start_rfkill_poll`.
- Dependencies: `htc.h`, mac80211 workqueue helpers, LED classdev, ath9k GPIO/BTCOEX hardware primitives, cfg80211 rfkill polling.
- Integration role: mirrors some non-HTC GPIO/BTCOEX policy, but adapted to HTC firmware/USB devices and delayed-work scheduling.
- Risks: BTCOEX support is product-string gated (`"wb193"`) and only handles the 3-wire scheme here; LEDs are toggled asynchronously through queued work, so ordering with teardown matters.
- Study notes: LED pin selection differs from non-HTC ath9k, with explicit handling for `AR9287`, `AR9271`, and `7010` devices.
