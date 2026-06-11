# Research: sources/bpf-next/drivers/leds/leds-sc27xx-bltc.c

Source group: `group-002067-972d489a4557`
Grouped report: `Docs/researches/groups/group-002067-972d489a4557_research.md`

## `sources/bpf-next/drivers/leds/leds-sc27xx-bltc.c`
Purpose: Spreadtrum SC27xx breathing light controller driver supporting direct brightness and hardware breathing patterns for up to three channels.

Important symbols/configuration: register definitions split global PMIC enables from per-channel BLTC registers; `sc27xx_led_pattern_set()` expects exactly 4 tuples representing rise/high/fall/low phases, clamps each `delta_t` to 125 ms steps, and programs curve/duty registers. `sc27xx_led_register()` assigns the default trigger `"pattern"`.

Dependencies/integration: requires parent `regmap`, base offset from DT `reg`, and active child nodes with per-child `reg` indices `< 3`; binds to `sprd,sc2731-bltc`.

Risks/study notes: the `repeat` parameter is ignored, so the ABI is effectively “program one hardware breathing loop mode.” `pattern_clear()` does not check return values of the two `regmap_write()` resets, so failure reporting is incomplete.
