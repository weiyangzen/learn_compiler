# Research: sources/bpf-next/drivers/video/backlight/mt6370-backlight.c

Source group: `group-003475-2c011be703dd`
Grouped report: `Docs/researches/groups/group-003475-2c011be703dd_research.md`

## `sources/bpf-next/drivers/video/backlight/mt6370-backlight.c`
Platform backlight driver for MediaTek/Richtek MT6370/MT6372 BLED blocks sitting behind a parent regmap. Important code is `mt6370_check_vendor_info()` selecting 11-bit vs 14-bit brightness encoding from hardware vendor ID, `mt6370_init_backlight_properties()` parsing multiple vendor-specific protection/PWM properties, and `mt6370_bl_update_status()` writing two-byte brightness plus GPIO/register enable state. Dependencies are parent regmap, optional `enable` GPIO, OF compatible match data, and the backlight core. Risks/study notes: DT compatible must match silicon vendor-ID class or probe fails, and brightness is stored as `value - 1` in registers so zero/nonzero boundaries are special.
