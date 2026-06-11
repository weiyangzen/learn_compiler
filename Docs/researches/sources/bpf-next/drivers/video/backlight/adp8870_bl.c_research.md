# Research: sources/bpf-next/drivers/video/backlight/adp8870_bl.c

Source group: `group-003474-73519c095d96`
Grouped report: `Docs/researches/groups/group-003474-73519c095d96_research.md`

## `sources/bpf-next/drivers/video/backlight/adp8870_bl.c`
- I2C backlight driver for ADP8870 with richer five-zone ambient-light handling and optional independent LED sink support.
- Main mechanics: `adp8870_bl_setup()` programs five brightness zones, ALS thresholds, PWM routing, and fade timing; `adp8870_bl_set()` disables/enables `CMP_AUTOEN` for manual override; `adp8870_led_probe()` mirrors the LED workqueue pattern from ADP8860.
- Integration/risk/study notes: depends entirely on platform data for zone thresholds, LED assignments, and optional ALS; revision-sensitive behavior exists (`revid == 0` forces `GDWN_DIS`), and the large sysfs surface can mutate chip state directly with minimal semantic checks.
