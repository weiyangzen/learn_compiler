# Research: sources/bpf-next/drivers/rtc/rtc-isl12022.c

Source group: `group-003144-d005dabcba3f`
Grouped report: `Docs/researches/groups/group-003144-d005dabcba3f_research.md`

## `sources/bpf-next/drivers/rtc/rtc-isl12022.c`
Purpose: regmap-based I2C RTC driver for ISL12022 with alarm support, battery-voltage status reporting, optional fixed 32 kHz clock output, temperature hwmon export, and SRAM-free core RTC behavior. Important symbols: register map `ISL12022_REG_*`, hwmon helpers on `ISL12022_REG_TEMP_L`, alarm workaround in `isl12022_rtc_set_alarm()` that first writes a non-matching weekday, IRQ setup via `isl12022_setup_irq()`, and DT-controlled battery trip thresholds in `isl12022_set_trip_levels()`. Dependencies/integration: regmap, RTC core, hwmon, common clock, IRQ handling, OF clock provider and battery-threshold properties. Risks/study notes: alarm enable/disable in Linux is modeled by masking the Linux IRQ line, while the chip itself lacks a clean global alarm enable; temperature status bits are refreshed indirectly by forcing a `BETA.TSE` write; feature set depends heavily on firmware/DT wiring.
