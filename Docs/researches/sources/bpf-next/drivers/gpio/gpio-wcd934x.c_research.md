# Research: sources/bpf-next/drivers/gpio/gpio-wcd934x.c

Source group: `group-001315-2ab8f0263533`
Grouped report: `Docs/researches/groups/group-001315-2ab8f0263533_research.md`

## `sources/bpf-next/drivers/gpio/gpio-wcd934x.c`
- Purpose: simple regmap-backed GPIO controller for Qualcomm WCD9340/WCD9341 audio codec GPIOs.
- Important symbols/config: only 5 pins (`WCD934X_NPINS`); direction is tracked in `WCD_REG_DIR_CTL_OFFSET`, values in `WCD_REG_VAL_CTL_OFFSET`, one bit per pin.
- Dependencies: parent device must expose a regmap via `dev_get_regmap()`, plus standard platform driver and gpiolib.
- Integration role: probe grabs the parent regmap, fills a minimal `gpio_chip`, and registers it as a sleeping GPIO controller.
- Risks/study notes: `wcd_gpio_get()` ignores the `regmap_read()` return value and returns whatever stayed in `value`; otherwise the driver is intentionally narrow and stateless.
