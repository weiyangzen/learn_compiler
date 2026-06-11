# Research: sources/bpf-next/drivers/leds/leds-88pm860x.c

Source group: `group-002064-a03fe3eb98d5`
Grouped report: `Docs/researches/groups/group-002064-a03fe3eb98d5_research.md`

## `sources/bpf-next/drivers/leds/leds-88pm860x.c`
- Purpose: Platform/MFD-backed driver for six PM860x RGB outputs, registering each color as a plain `led_classdev`.
- Important symbols/config: `struct pm860x_led`, per-port resources `control`/`blink`, current config via `iset`, and shared power gating through `led_power_set()`.
- Integration/risks/study notes: depends on `pm860x` MFD helpers and optional DT child lookup for `marvell,88pm860x-iset`. The off path reads three consecutive control registers to decide when to drop oscillator power; most PMIC register helper return values are ignored, so error propagation is minimal.
