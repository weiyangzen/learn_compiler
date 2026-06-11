# Research: sources/bpf-next/drivers/leds/led-class-flash.c

Source group: `group-002064-a03fe3eb98d5`
Grouped report: `Docs/researches/groups/group-002064-a03fe3eb98d5_research.md`

## `sources/bpf-next/drivers/leds/led-class-flash.c`
- Purpose: Core flash-LED class glue that adds sysfs control and common helpers on top of `struct led_classdev_flash`.
- Important symbols/config: `led_flash_fault_names[]`, sysfs attributes `flash_brightness`, `flash_strobe`, `flash_timeout`, `flash_fault`, and helper wrappers `led_set_flash_*`, `led_get_flash_fault()`, `led_update_flash_brightness()`.
- Integration/risks/study notes: integrates driver-provided `led_flash_ops` with generic LED registration through `led_classdev_flash_register_ext()`. Key behavior is `led_clamp_align()` rounding values to `[min,max]` and `step`; drivers with sparse/nonlinear hardware ranges still need their own snapping logic.
