# Research: sources/bpf-next/drivers/leds/led-core.c

Source group: `group-002064-a03fe3eb98d5`
Grouped report: `Docs/researches/groups/group-002064-a03fe3eb98d5_research.md`

## `sources/bpf-next/drivers/leds/led-core.c`
- Purpose: Runtime LED behavior core: brightness setting, deferred work, software blinking, multicolor trigger helpers, default-pattern loading, and name composition support.
- Important symbols/config: ordered work items `set_brightness_work`, software blink timer `blink_timer`, flag-driven state machine in `work_flags`, `led_compose_name()`, and firmware parsing helpers like `led_init_default_state_get()`.
- Integration/risks/study notes: heavily coupled to `led-class.c` and trigger code; supports both non-sleeping and blocking backends. The deferred brightness/blink logic is subtle and concurrency-sensitive, especially the separate handling of `LED_SET_BRIGHTNESS_OFF` vs `LED_SET_BRIGHTNESS`.
