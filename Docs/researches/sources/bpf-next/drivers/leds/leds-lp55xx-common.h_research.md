# Research: sources/bpf-next/drivers/leds/leds-lp55xx-common.h

Source group: `group-002066-f3d3e271288d`
Grouped report: `Docs/researches/groups/group-002066-f3d3e271288d_research.md`

## `sources/bpf-next/drivers/leds/leds-lp55xx-common.h`
- Purpose: public interface and data model for the LP55xx common layer.
- Important symbols: `LP55xx_BYTES_PER_PAGE`, engine index/mode enums, sysfs attribute-generation macros (`LP55XX_DEV_ATTR_ENGINE_*`, `LP55XX_DEV_ATTR_MASTER_FADER`), and the core structs `lp55xx_reg`, `lp55xx_device_config`, `lp55xx_engine`, `lp55xx_chip`, `lp55xx_led`.
- Integration role: chip drivers instantiate `lp55xx_device_config` and expose callbacks/register layout; common code consumes that to implement generic behavior.
- Dependencies: pulls in `linux/led-class-multicolor.h`; the rest of the contract assumes platform data type `struct lp55xx_platform_data` from `<linux/platform_data/leds-lp55xx.h>`.
- Risks/study notes: `lp55xx_device_config` mixes addresses, shifts, and masks in `lp55xx_reg` unions, so incorrect initializer fields are easy to write; `lp55xx_chip.engines` is sized by `LP55XX_ENGINE_MAX`, which is numerically `3`, matching the three supported engines.
