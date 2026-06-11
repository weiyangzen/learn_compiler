# Research: sources/bpf-next/drivers/net/wireless/ath/ath9k/gpio.c

Source group: `group-002761-b5a0196ee9af`
Grouped report: `Docs/researches/groups/group-002761-b5a0196ee9af_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath9k/gpio.c`
- Purpose: non-HTC ath9k GPIO-adjacent features: LED control, rfkill polling, and Bluetooth coexistence timers/workflows.
- Important symbols: LED helpers `ath_fill_led_pin`, `ath_init_leds`, `ath_deinit_leds`; rfkill helpers `ath_is_rfkill_set`, `ath9k_rfkill_poll_state`, `ath_start_rfkill_poll`; BTCOEX logic `ath_detect_bt_priority`, timer callbacks `ath_btcoex_period_timer`/`ath_btcoex_no_stomp_timer`, and lifecycle functions `ath9k_start_btcoex`, `ath9k_stop_btcoex`, `ath9k_init_btcoex`.
- Dependencies: `ath9k.h`, LED classdev API, cfg80211 rfkill polling, timer API, power-save wrappers, and hardware BTCOEX/MCI helpers.
- Integration role: driver-side policy code layered over generic ath9k GPIO and BTCOEX hardware primitives.
- Risks: timer callbacks mix power-state checks, GPIO sampling, and coexistence state machines; MCI and legacy coexistence paths diverge substantially.
- Study notes: LED polarity is configurable (`led_active_high`), and rfkill polling is only enabled when hardware advertises `ATH9K_HW_CAP_RFSILENT`.
