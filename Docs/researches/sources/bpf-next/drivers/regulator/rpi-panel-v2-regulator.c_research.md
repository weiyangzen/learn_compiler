# Research: sources/bpf-next/drivers/regulator/rpi-panel-v2-regulator.c

Source group: `group-003131-79f524567970`
Grouped report: `Docs/researches/groups/group-003131-79f524567970_research.md`

## `sources/bpf-next/drivers/regulator/rpi-panel-v2-regulator.c`
- Purpose: much smaller Raspberry Pi touchscreen v2 MCU driver exposing the device as a PWM backlight controller plus a regmap-backed GPIO block for LCD/CTP reset bits.
- Important symbols/configuration: only three registers are used (`REG_ID`, `REG_POWERON`, `REG_PWM`); PWM writes duty plus `PWM_BL_ENABLE`; two GPIOs are exported through `gpio-regmap` from `REG_POWERON`.
- Dependencies/integration: I2C regmap plus `pwm_chip` and `gpio_regmap`; unlike the earlier ATTINY driver, there is no regulator framework usage here despite the filename.
- Risks/study notes: no ID/version validation is performed in `probe()`, and `shutdown()` forcibly clears PWM and power state. The file is effectively a minimal control surface around a very small MCU register map.
