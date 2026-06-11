# Research: sources/bpf-next/drivers/leds/leds-is31fl319x.c

Source group: `group-002065-d92b237cda85`
Grouped report: `Docs/researches/groups/group-002065-d92b237cda85_research.md`

## `sources/bpf-next/drivers/leds/leds-is31fl319x.c`
Purpose: ISSI IS31FL319x family I2C LED driver supporting multiple chip variants, cached PWM state, per-child current limits, and optional shutdown GPIO. Key elements are chip descriptors (`is31fl319x_chipdef`), per-family `brightness_set` implementations, regmap cache configuration to avoid problematic readback, and DT parsing that maps child `reg` plus `led-max-microamp`. Dependencies are I2C/regmap, fwnode child nodes, optional GPIO, and LED class registration. Integration role: variant-unifying driver where global current is chosen conservatively as the minimum across configured LEDs; risks include many unchecked `regmap_write()` calls during probe setup, use of cache reads as authoritative PWM state, and chip-wide rather than per-channel current enforcement.
