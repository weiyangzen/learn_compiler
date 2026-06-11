# Research: sources/bpf-next/drivers/leds/leds-lm3697.c

Source group: `group-002065-d92b237cda85`
Grouped report: `Docs/researches/groups/group-002065-d92b237cda85_research.md`

## `sources/bpf-next/drivers/leds/leds-lm3697.c`
Purpose: TI LM3697 driver with up to two control banks, each mapped to one or more HVLED strings and using shared LMU brightness/ramp helpers. Important symbols are `struct lm3697_led`, `lm3697_brightness_set()`, `lm3697_probe_dt()` for per-child bank and `led-sources` parsing, and `lm3697_init()` which resets/configures the chip and per-bank ramp settings. Dependencies are I2C/regmap, optional enable GPIO and regulator, child fwnodes, and `leds-ti-lmu-common`. Integration role: bank-based backlight driver that routes strings to control A/B and exposes one LED per bank; risks include no regulator enable path despite storing a regulator handle, loose error handling in init, and dependence on DT children not exceeding two banks.
