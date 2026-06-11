# Research: sources/bpf-next/drivers/net/wireless/realtek/rtw88/led.c

Source group: `group-002881-c147f042eda8`
Grouped report: `Docs/researches/groups/group-002881-c147f042eda8_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtw88/led.c`
- Purpose: optional LED integration for `CONFIG_RTW88_LEDS`, exposing a mac80211 throughput-triggered LED and chip-specific brightness control.
- Important functions: `rtw_led_init()` registers `rtw88-<devname>` as a `led_classdev`, installs a fixed throughput-to-blink table via `ieee80211_create_tpt_led_trigger()`, and enables `brightness_set_blocking = rtw_led_set`; `rtw_led_deinit()` forces LED off then unregisters.
- Dependencies: requires `chip->ops->led_set` to exist; uses mac80211 LED trigger support and Linux LED class registration.
- Integration role: thin wrapper that connects generic LED infrastructure to chip callbacks, guarded entirely by runtime availability of `led_set`.
- Risks: no error recovery beyond logging failed registration; LED operations execute under `rtwdev->mutex`, so chip LED callbacks must not deadlock or sleep incorrectly.
- Study notes: copyright year is `2025`, unlike most older files here.
