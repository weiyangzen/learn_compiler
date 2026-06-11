# Research: sources/bpf-next/drivers/rtc/rtc-ds3232.c

Source group: `group-003144-d005dabcba3f`
Grouped report: `Docs/researches/groups/group-003144-d005dabcba3f_research.md`

## `sources/bpf-next/drivers/rtc/rtc-ds3232.c`
Purpose: shared regmap-based driver for I2C DS3232 and SPI DS3234 parts, covering time, one alarm, battery-backed SRAM nvmem, and optional hwmon temperature export. Important symbols: register map `DS3232_REG_*`, `ds3232_probe()` as common initializer, `ds3232_check_rtc_status()` clearing status/control bits, `ds3232_hwmon_*`, and dual transport frontends `ds3232_i2c_probe()` / `ds3234_probe()`. Dependencies/integration: regmap, RTC core, hwmon, NVMEM, optional PM wakeup, I2C/SPI driver registration. Risks/study notes: only Alarm1 is used; 12-hour decode in `ds3232_read_time()` looks wrong for 12 AM/PM edge cases because it adds 12 for PM without normalizing midnight/noon; IRQ handler always returns `IRQ_HANDLED`, which hides spurious interrupts.
