# Research: sources/bpf-next/drivers/video/backlight/Kconfig

Source group: `group-003474-73519c095d96`
Grouped report: `Docs/researches/groups/group-003474-73519c095d96_research.md`

## `sources/bpf-next/drivers/video/backlight/Kconfig`
- Configuration menu for LCD-class and backlight-class support plus a large catalog of specific panel/backlight drivers.
- Core switches are `LCD_CLASS_DEVICE` and `BACKLIGHT_CLASS_DEVICE`; individual drivers declare their bus/MFD/arch dependencies here, and some select common helpers like `REGMAP_I2C`, `LEDS_CLASS`, or other panel drivers.
- Integration/study notes: this is the feature-selection index for the backlight subtree; use it with `backlight/Makefile` to see which source files are reachable and what prerequisite subsystems each one expects.
