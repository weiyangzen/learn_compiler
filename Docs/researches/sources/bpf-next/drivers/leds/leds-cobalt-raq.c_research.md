# Research: sources/bpf-next/drivers/leds/leds-cobalt-raq.c

Source group: `group-002064-a03fe3eb98d5`
Grouped report: `Docs/researches/groups/group-002064-a03fe3eb98d5_research.md`

## `sources/bpf-next/drivers/leds/leds-cobalt-raq.c`
- Purpose: Built-in platform driver for Cobalt RaQ LEDs, exposing separate `web` and `power-off` indicators.
- Important symbols/config: shared global `led_value` protected by `led_value_lock`, LED bits `LED_WEB` and `LED_POWER_OFF`, and a default `power-off` trigger for the second LED.
- Integration/risks/study notes: both LEDs share one MMIO byte, so all updates serialize through the spinlock and cached `led_value`. This is classic non-devm legacy code, but the behavior is straightforward and tightly scoped.
