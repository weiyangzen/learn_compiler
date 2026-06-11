# Research: sources/bpf-next/drivers/leds/flash/Kconfig

Source group: `group-002063-403e294f3d20`
Grouped report: `Docs/researches/groups/group-002063-403e294f3d20_research.md`

## `sources/bpf-next/drivers/leds/flash/Kconfig`
- Purpose: configuration menu for flash/torch LED drivers, only visible when `LEDS_CLASS_FLASH` is enabled.
- Important symbols/configuration: it covers GPIO-only parts (`LEDS_AAT1290`, `LEDS_RT8515`, `LEDS_SGM3140`), I2C/regmap devices (`LEDS_AS3645A`, `LEDS_LM3601X`, `LEDS_RT4505`, `LEDS_SY7802`, `LEDS_TPS6131X`), PMIC/MFD-backed drivers (`LEDS_MAX77693`, `LEDS_MT6360`, `LEDS_MT6370_FLASH`, `LEDS_QCOM_FLASH`), and ExpressWire-based `LEDS_KTD2692`.
- Dependencies/integration: several entries optionally integrate with V4L2 flash via the permissive pattern `depends on V4L2_FLASH_LED_CLASS || !V4L2_FLASH_LED_CLASS`, meaning the driver works with or without the media-side helper enabled.
- Risks/study notes: this menu is a useful index of transport type and subsystem coupling. `LEDS_KTD2692` is the only visible user of `LEDS_EXPRESSWIRE` in this subset.
