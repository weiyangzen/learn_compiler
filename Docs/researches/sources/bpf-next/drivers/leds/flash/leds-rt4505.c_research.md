# Research: sources/bpf-next/drivers/leds/flash/leds-rt4505.c

Source group: `group-002063-403e294f3d20`
Grouped report: `Docs/researches/groups/group-002063-403e294f3d20_research.md`

## `sources/bpf-next/drivers/leds/flash/leds-rt4505.c`
- Purpose: regmap/I2C flash+torch driver for Richtek RT4505 with LED flash class and V4L2 external strobe support.
- Important symbols/configuration: `struct rt4505_priv` owns regmap, mutex, a single `led_classdev_flash`, and optional `v4l2_flash`. Register handling centers on `RT4505_REG_CONFIG`, `RT4505_REG_ILED`, `RT4505_REG_ENABLE`, and `RT4505_REG_FLAGS`. Torch brightness and flash current/time are converted directly from framework settings to register fields.
- Dependencies/integration: DT-compatible `"richtek,rt4505"`; expects one child node carrying torch current, flash current, and flash timeout properties. Registers are exposed through a simple access-filtered regmap.
- Risks/study notes: the driver resets hardware on probe and again on shutdown, which is good for fail-safe behavior. It uses explicit brightness getter logic by reading back enable/current registers. V4L2 release happens only in `.remove`, so probe failures after `v4l2_flash_init()` would need careful review, though the visible path returns immediately on error.
