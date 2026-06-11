# Research: sources/bpf-next/drivers/rtc/rtc-pcf2123.c

Source group: `group-003146-5d99e4037694`
Grouped report: `Docs/researches/groups/group-003146-5d99e4037694_research.md`

## `sources/bpf-next/drivers/rtc/rtc-pcf2123.c`
- Purpose: SPI/regmap RTC driver for NXP PCF2123 / Micro Crystal RV2123, with offset correction and minute-resolution alarms.
- Important symbols: `PCF2123_REG_*`, control bits `CTRL1_*`/`CTRL2_*`, offset logic `OFFSET_*`, `pcf2123_reset()`, `pcf2123_rtc_irq()`.
- Dependencies/integration: SPI driver with regmap using custom read/write flag masks, optional IRQ, OF matches `nxp,pcf2123` and `microcrystal,rv2123`.
- Risks: alarm hardware lacks seconds granularity and the driver only programs minute/hour/day with weekday disabled, so callers must respect `RTC_FEATURE_ALARM_RES_MINUTE`; `read_alarm()` reports `enabled` but not `pending`; reset/probe path treats an invalid initial time read as a reason to software-reset the chip.
- Study notes: offset register supports fine/coarse modes and the driver deliberately prefers coarse mode for overlapping values; probe will attempt `pcf2123_reset()` if the oscillator-stop bit made the first time read fail.
