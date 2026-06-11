# Research: sources/bpf-next/drivers/leds/leds-max77705.c

Source group: `group-002066-f3d3e271288d`
Grouped report: `Docs/researches/groups/group-002066-f3d3e271288d_research.md`

## `sources/bpf-next/drivers/leds/leds-max77705.c`
- Purpose: MAX77705 RGB/single-color LED driver with multicolor support and hardware blink programming.
- Important symbols/config: `struct max77705_led`, `max77705_leds_regmap_config`, blink timing macros from `max77705-private.h`, `MAX77705_LED_NUM_LEDS=4`.
- Core behavior: `max77705_rgb_blink()` maps user delays onto compact hardware timing fields; `max77705_led_brightness_set()` iterates sub-LED channels, writes brightness registers, and toggles channel enable bits in `LEDEN`.
- Integration role: platform child driver creating its own regmap on the parent I2C client; supports either RGB composite LEDs (`color = LED_COLOR_ID_RGB` with child subnodes) or single-color LEDs.
- Dependencies: multicolor LED framework, MAX77705 private register definitions, fwnode child parsing.
- Risks/study notes: `max77705_add_led()` ignores the return value of `max77705_parse_subled()` in the single-color path; all LEDs share one blink register (`LEDBLNK`), so blink behavior is effectively device-global.
