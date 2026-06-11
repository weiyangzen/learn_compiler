# Research: sources/bpf-next/drivers/leds/leds-lm3642.c

Source group: `group-002065-d92b237cda85`
Grouped report: `Docs/researches/groups/group-002065-d92b237cda85_research.md`

## `sources/bpf-next/drivers/leds/leds-lm3642.c`
Purpose: TI LM3642 flash/torch/indicator driver using regmap plus sysfs knobs for torch/strobe external pin control. Important symbols are `lm3642_control()`, which updates current and enable/mode bits, `lm3642_chip_init()` for TX pin configuration, and brightness setters guarded by the new `guard(mutex)` cleanup macro. Dependencies are I2C/regmap, platform data, three LED class devices, and per-LED sysfs groups. Integration role: simple multi-function flash controller with optional external pin participation; risks include platform-data-only setup, bitfield-heavy mode construction that is easy to misread, and legacy registration/unregistration paths.
