# Research: sources/bpf-next/drivers/net/wireless/ath/carl9170/led.c

Source group: `group-002765-ef76bcabe055`
Grouped report: `Docs/researches/groups/group-002765-ef76bcabe055_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/carl9170/led.c`
- Purpose: GPIO-backed LED control, with optional registration into the Linux LED subsystem.
- Baseline functions are always available: `carl9170_led_set_state()` writes GPIO data, and `carl9170_led_init()` configures GPIO 0/1 as outputs and turns LEDs off.
- Under `CONFIG_CARL9170_LEDS`, delayed-work driven blink aggregation is enabled. `carl9170_led_update()` coalesces state changes across up to `AR9170_NUM_LEDS`, computes a blink delay from toggle frequency, writes GPIO state, and requeues itself if activity continues.
- `carl9170_led_set_brightness()` is the LED class callback. It does not write hardware immediately; it records toggles and schedules deferred work, which reduces register churn and collapses bursts.
- `carl9170_led_register()` registers LED class devices named `carl9170-<wiphy>::tx` and optionally `::assoc`, with triggers from mac80211. `carl9170_led_unregister()` tears them down safely.
- Risks/study notes: LED writes are suppressed when the device is not accepting commands. Behavior also depends on the runtime `CARL9170_ONE_LED` feature flag, but the source for that flag is not visible here.
