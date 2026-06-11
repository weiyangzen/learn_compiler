# Research: sources/bpf-next/drivers/gpio/gpio-madera.c

Source group: `group-001310-5583a275d0b7`
Grouped report: `Docs/researches/groups/group-001310-5583a275d0b7_research.md`

## `sources/bpf-next/drivers/gpio/gpio-madera.c`
- Purpose: GPIO support for Cirrus Logic Madera codecs/PMICs, backed by codec regmap registers.
- Important symbols/configuration: each GPIO consumes two control registers with stride 2; direction is in `MADERA_GPIOx_CTRL_2`, level in `CTRL_1`; chip `ngpio` is selected by `madera->type`, and optional fixed base comes from `madera->pdata.gpio_base`.
- Dependencies/integration: platform driver under Madera MFD; after gpiochip registration it also adds an explicit pin range to `"madera-pinctrl"` because GPIO-to-pin mapping is fixed.
- Risks/study notes: unknown `madera->type` is fatal; `gpiochip_add_pin_range()` is not devm-managed and failure after gpiochip registration returns error; usable only alongside the matching pinctrl driver as noted by `MODULE_SOFTDEP`.
