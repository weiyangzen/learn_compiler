# Research: sources/bpf-next/drivers/leds/flash/leds-rt8515.c

Source group: `group-002063-403e294f3d20`
Grouped report: `Docs/researches/groups/group-002063-403e294f3d20_research.md`

## `sources/bpf-next/drivers/leds/flash/leds-rt8515.c`
- Purpose: GPIO-driven flash/torch driver for an older Richtek RT8515-like part with no register interface, using pulse counts on GPIOs to step intensity and a timer to auto-power down flash.
- Important symbols/configuration: `struct rt8515` stores two GPIOs (`enable_torch`, `enable_flash`), optional regulator pointer, powerdown timer, timeout, and computed max flash/torch intensity. `rt8515_gpio_brightness_commit()` encodes brightness by toggling a GPIO line repeatedly.
- Dependencies/integration: platform driver matched by `"richtek,rt8515"`; DT child provides `flash-max-microamp`, `led-max-microamp`, and optionally `flash-max-timeout-us`. Parent fwnode also carries resistor values `richtek,rfs-ohms` and `richtek,rts-ohms` used to estimate hardware current ceilings. Registers into LED flash class and optionally V4L2 flash.
- Risks/study notes: `struct regulator *reg` exists but is never requested or used in the visible code. Brightness programming is timing-sensitive and inherently approximate because it depends on GPIO pulse counts. Flash state is represented by a pending timer rather than hardware readback. V4L2 init failure is tolerated, leaving only the classdev path active.
