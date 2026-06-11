# Research: sources/bpf-next/drivers/leds/leds-lm36274.c

Source group: `group-002065-d92b237cda85`
Grouped report: `Docs/researches/groups/group-002065-d92b237cda85_research.md`

## `sources/bpf-next/drivers/leds/leds-lm36274.c`
Purpose: TI LM36274 backlight/LED driver built on shared LMU brightness helpers. Important pieces are `lm36274_parse_dt()` expecting exactly one child with `led-sources`, `lm36274_init()` programming the enable bitmap plus `LM36274_BL_EN`, and `lm36274_brightness_set()` delegating to `ti_lmu_common_set_brightness()`. Dependencies are parent TI LMU MFD regmap/register definitions, LED init data, and one child fwnode. Integration role: thin platform bridge from DT-described output strings to LMU common brightness handling; risks are very rigid DT shape requirements and a missing semicolon after `module_platform_driver(lm36274_driver)` in the visible code.
