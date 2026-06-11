# Research: sources/bpf-next/drivers/leds/leds-max5970.c

Source group: `group-002066-f3d3e271288d`
Grouped report: `Docs/researches/groups/group-002066-f3d3e271288d_research.md`

## `sources/bpf-next/drivers/leds/leds-max5970.c`
- Purpose: platform LED driver for MAX5970/MAX5978 hot-swap controller LEDs via parent regmap.
- Important symbols/config: `struct max5970_led`, `MAX5970_REG_LED_FLASH`, `MAX5970_NUM_LEDS`.
- Core behavior: brightness is binary; `max5970_led_set_brightness()` clears or sets the bit for the given LED index in the flash/LED control register.
- Integration role: probe walks the parent device’s `leds` child node, creates one `led_classdev` per child `reg`, and binds to parent regmap from the MFD/core device.
- Dependencies: `linux/mfd/max5970.h`, regmap, firmware node helpers.
- Risks/study notes: returns the last registration result; if no valid LED nodes are found, probe returns `-ENODEV`. LED polarity is inverted in code terms (`!brightness ? BIT(index) : 0`), so hardware “1 means off” is assumed.
