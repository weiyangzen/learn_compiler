# Research: sources/bpf-next/drivers/mfd/lm3533-core.c

Source group: `group-002290-f3c9eac0a4b1`
Grouped report: `Docs/researches/groups/group-002290-f3c9eac0a4b1_research.md`

## `sources/bpf-next/drivers/mfd/lm3533-core.c`
Purpose: LM3533 MFD core handling regmap access, chip enable GPIO, boost configuration, output routing sysfs, and child creation for ALS, backlights, and LEDs.  
Important symbols/configuration: exported helpers `lm3533_read/write/update`, boost setters, HVLED/LVLED routing helpers, visibility-filtered sysfs attributes `output_hvled*` / `output_lvled*`, and child arrays `lm3533_*_devs`.  
Dependencies/integration: depends on platform data (`struct lm3533_platform_data`) rather than DT, I2C regmap, GPIO descriptor for HWEN, and child drivers `"lm3533-als"`, `"lm3533-backlight"`, `"lm3533-leds"`.  
Risks/study notes: init does not fail if some child registration helpers return errors unless sysfs creation or base setup fails, so partial-population behavior is worth checking.
