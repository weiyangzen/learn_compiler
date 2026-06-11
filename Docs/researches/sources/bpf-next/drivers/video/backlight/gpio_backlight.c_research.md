# Research: sources/bpf-next/drivers/video/backlight/gpio_backlight.c

Source group: `group-003475-2c011be703dd`
Grouped report: `Docs/researches/groups/group-003475-2c011be703dd_research.md`

## `sources/bpf-next/drivers/video/backlight/gpio_backlight.c`
Simple boolean backlight driver that maps backlight brightness to a single GPIO output. Key elements are `struct gpio_backlight`, `gpio_backlight_update_status()`, `controls_device()` filtering against optional platform data, and DT/property-driven default-on handling. Dependencies are GPIO descriptors, generic firmware properties, optional platform data, OF matching, and the backlight core. Study note: `max_brightness` is fixed to `1`, so this is really an on/off backlight; initial power state differs depending on whether boot used DT phandle linkage or direct GPIO readback.
