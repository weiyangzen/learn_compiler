# Research: sources/bpf-next/drivers/leds/leds-an30259a.c

Source group: `group-002064-a03fe3eb98d5`
Grouped report: `Docs/researches/groups/group-002064-a03fe3eb98d5_research.md`

## `sources/bpf-next/drivers/leds/leds-an30259a.c`
- Purpose: I2C/regmap driver for Panasonic `AN30259A`, supporting up to three LEDs with direct brightness and slope-mode blinking.
- Important symbols/config: per-channel `AN30259A_REG_LEDCC`, `REG_SLOPE`, `LEDCNT*` timing registers, 500ms slope resolution, 7.5s max blink period, and `default-state` handling from firmware.
- Integration/risks/study notes: uses `devm_led_classdev_register_ext()` with per-child `reg` addressing and legacy `devicename/default_label` naming. Blink support is hardware-specific and only accepts equal-resolution steps; study `sloping` state because brightness and blink paths share `LED_ON` register bits.
