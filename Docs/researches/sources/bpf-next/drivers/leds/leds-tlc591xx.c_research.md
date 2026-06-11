# Research: sources/bpf-next/drivers/leds/leds-tlc591xx.c

Source group: `group-002067-972d489a4557`
Grouped report: `Docs/researches/groups/group-002067-972d489a4557_research.md`

## `sources/bpf-next/drivers/leds/leds-tlc591xx.c`
Purpose: regmap-backed I2C LED driver for TI TLC59108/TLC59116 devices.

Important symbols/configuration: `tlc591xx_set_mode()` initializes MODE1/MODE2 into dimming mode; each `tlc591xx_led` uses `tlc591xx_set_ledout()` to choose OFF/ON/DIM and `tlc591xx_set_pwm()` for intermediate brightness. Device-specific limits come from the matched `struct tlc591xx` (`max_leds`, `reg_ledout_offset`).

Dependencies/integration: OF child nodes with `reg` select individual outputs; matched compatibles are `ti,tlc59116` and `ti,tlc59108`.

Risks/study notes: `max_brightness` is set to 256 even though PWM is 8-bit; the code reserves exact value 256 to mean direct “fully on” rather than PWM dimming, which is intentional but easy to miss. No blink/group mode programming is exposed.
