# Research: sources/bpf-next/drivers/leds/led-class-multicolor.c

Source group: `group-002064-a03fe3eb98d5`
Grouped report: `Docs/researches/groups/group-002064-a03fe3eb98d5_research.md`

## `sources/bpf-next/drivers/leds/led-class-multicolor.c`
- Purpose: Multicolor LED class support, exposing per-subLED intensities and color indices through sysfs and providing brightness-to-component scaling.
- Important symbols/config: `led_mc_calc_color_components()`, sysfs attrs `multi_intensity` and `multi_index`, and registration helpers `led_classdev_multicolor_register_ext()` / devm variant.
- Integration/risks/study notes: sits on top of core LED registration by setting `LED_MULTI_COLOR` and extra groups. `multi_intensity_store()` trusts input count/order and does not clamp against per-subLED maxima, so effective validation is left to drivers and later brightness application.
