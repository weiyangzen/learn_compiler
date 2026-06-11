# Research: sources/bpf-next/drivers/leds/rgb/leds-ncp5623.c

Source group: `group-002067-972d489a4557`
Grouped report: `Docs/researches/groups/group-002067-972d489a4557_research.md`

## `sources/bpf-next/drivers/leds/rgb/leds-ncp5623.c`
Purpose: multicolor LED driver for ON Semiconductor NCP5623.

Important symbols/configuration: the device is exposed as one `led_classdev_mc`; `ncp5623_brightness_set()` writes per-channel PWM values and then a global current register, while `ncp5623_pattern_set()` implements a one-step dimming transition with hardware upward/downward step registers and tracks an estimated busy window in `ncp->delay`.

Dependencies/integration: probe expects a `multi-led` child node containing per-color subnodes with `color` and `reg`. Uses raw SMBus writes with the chip’s packed command format.

Risks/study notes: `pattern_set()` ignores `len` and `repeat` and only looks at `pattern[0]`. Busy-state handling is heuristic, based on expected time-to-complete rather than device readback.
