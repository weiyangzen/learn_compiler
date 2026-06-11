# Research: sources/bpf-next/drivers/leds/leds-max77650.c

Source group: `group-002066-f3d3e271288d`
Grouped report: `Docs/researches/groups/group-002066-f3d3e271288d_research.md`

## `sources/bpf-next/drivers/leds/leds-max77650.c`
- Purpose: platform LED driver for up to three MAX77650/77651 PMIC LEDs.
- Important symbols/config: register base pairs `LED_A_BASE`/`LED_B_BASE`, enable/brightness masks, `MAX77650_LED_TOP_DEFAULT`.
- Core behavior: `max77650_led_brightness_set()` writes enable bits plus 5-bit brightness into per-LED A registers; probe initializes each configured LED’s A/B registers to defaults and finally enables master LED control in `MAX77650_REG_CNFG_LED_TOP`.
- Integration role: child driver of the MAX77650 MFD using parent regmap; one child node per LED (`reg` 0..2).
- Dependencies: `linux/mfd/max77650.h`, regmap, fwnode-based LED registration.
- Risks/study notes: probe rejects zero or >3 child nodes; brightness defaults are register-programmed after LED registration, so initial visible state is defined in software, not inherited.
