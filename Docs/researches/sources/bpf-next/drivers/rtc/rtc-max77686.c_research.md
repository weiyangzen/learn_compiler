# Research: sources/bpf-next/drivers/rtc/rtc-max77686.c

Source group: `group-003145-739cfba8003d`
Grouped report: `Docs/researches/groups/group-003145-739cfba8003d_research.md`

## `sources/bpf-next/drivers/rtc/rtc-max77686.c`
- Purpose: Shared RTC driver for MAX77686/MAX77802/MAX77620/MAX77714 PMIC families, handling model-specific register maps, separate RTC I2C/regmap setup, alarms, and wake-capable virtual IRQs.
- Important symbols/configuration: `struct max77686_rtc_driver_data` drives per-chip differences; logical register offsets mapped through `map[]`; update sequencing via `max77686_rtc_update()` with required delays; MAX77802 uses separate `RTC_AE1` alarm enable register while others embed enable bits in alarm fields.
- Dependencies/integration: parent MFD regmap/IRQ domain, optional ancillary I2C device for RTC block, regmap-IRQ chip, RTC core, PM sleep hooks.
- Risks/study notes: year handling differs sharply between `alarm_enable_reg` and non-`alarm_enable_reg` chips; suspend disables parent shared IRQ for some variants to avoid accesses before I2C resume; alarm pending status may be unavailable on some models (`MAX77686_INVALID_REG`).
