# Research: sources/bpf-next/drivers/leds/leds-lm355x.c

Source group: `group-002065-d92b237cda85`
Grouped report: `Docs/researches/groups/group-002065-d92b237cda85_research.md`

## `sources/bpf-next/drivers/leds/leds-lm355x.c`
Purpose: flash/torch/indicator driver for TI LM3554/LM3556 chips using variant-specific register tables. Core logic is `lm355x_control()`, which reads fault flags, programs brightness/current bits for the requested mode, optionally hands control to external pins, and updates operation mode. Dependencies are I2C/regmap, platform data, three LED class devices, and an LM3556-only `pattern` sysfs attribute. Integration role: exposes separate `flash`, `torch`, and `indicator` LEDs from one chip; risks include platform-data-only configuration, legacy un-managed LED registration, and a visible typo in driver name setup (`LM355x_NAME`) that depends on external macro definitions to compile.
