# Research: sources/bpf-next/drivers/leds/leds-cobalt-qube.c

Source group: `group-002064-a03fe3eb98d5`
Grouped report: `Docs/researches/groups/group-002064-a03fe3eb98d5_research.md`

## `sources/bpf-next/drivers/leds/leds-cobalt-qube.c`
- Purpose: Very small platform driver for the single front LED on Cobalt Qube/RaQ hardware.
- Important symbols/config: two hardware bits `LED_FRONT_LEFT`/`RIGHT`, one exported LED `qube::front`, and direct `writeb()` to a mapped register.
- Integration/risks/study notes: no locking or per-instance state; the one logical LED drives both front indicators together. Off writes the bitwise complement of the on-mask, so correctness relies on the hardware’s expected active-low layout.
