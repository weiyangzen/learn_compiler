# Research: sources/bpf-next/drivers/video/backlight/led_bl.c

Source group: `group-003475-2c011be703dd`
Grouped report: `Docs/researches/groups/group-003475-2c011be703dd_research.md`

## `sources/bpf-next/drivers/video/backlight/led_bl.c`
Backlight driver that federates one or more LED class devices into a single backlight device, optionally remapping brightness through a DT `brightness-levels` table. Important logic includes `led_bl_get_leds()` validating identical LED ranges, `led_bl_parse_levels()` deriving backlight brightness indices from actual LED brightness, and `led_bl_remove()` restoring LED sysfs control. Dependencies are OF phandles to LEDs, `led_set_brightness()`, device links to LED suppliers, and direct LED sysfs enable/disable calls. Risks/study notes: this is a bridge between two Linux subsystems, so LED sysfs is intentionally suppressed while the backlight device owns the LEDs.
