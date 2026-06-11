# Research: sources/bpf-next/drivers/leds/leds-aw2013.c

Source group: `group-002064-a03fe3eb98d5`
Grouped report: `Docs/researches/groups/group-002064-a03fe3eb98d5_research.md`

## `sources/bpf-next/drivers/leds/leds-aw2013.c`
- Purpose: Regmap/regulator-backed driver for Awinic `AW2013`, supporting three LEDs with brightness and hardware blink timing.
- Important symbols/config: power/reset through `AW2013_RSTR` and `GCR`, channel enable `LCTR`, blink timing registers `LEDT0..2`, per-child `reg` plus optional `led-max-microamp`, and `aw2013_chip_enable()/disable()` for regulator gating.
- Integration/risks/study notes: uses two supplies (`vcc`, `vio`) and per-LED blocking brightness/blink ops. Study the power-gating logic carefully: chip enable/disable decisions are based on cached `cdev.brightness` state, so correctness depends on how the LED core updates brightness around callbacks.
