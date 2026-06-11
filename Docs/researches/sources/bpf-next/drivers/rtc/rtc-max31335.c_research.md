# Research: sources/bpf-next/drivers/rtc/rtc-max31335.c

Source group: `group-003145-739cfba8003d`
Grouped report: `Docs/researches/groups/group-003145-739cfba8003d_research.md`

## `sources/bpf-next/drivers/rtc/rtc-max31335.c`
- Purpose: I2C RTC driver for MAX31331/MAX31335 with time/alarm, RAM-backed nvmem, optional temperature hwmon, trickle charger setup, and clock output provider.
- Important symbols/configuration: per-chip `struct chip_desc`, regmap with custom volatile logic, alarm enable/status bits in `INT_EN1/STATUS1`, `max31335_trickle_charger_setup()` parsing device properties, `max31335_clkout_ops`, nvmem window size 32 bytes.
- Dependencies/integration: regmap/I2C, RTC core, OF/device properties, optional threaded IRQ, nvmem, hwmon, common clock framework.
- Risks/study notes: visible register definitions include `MAX31335_MONTH` and `MAX31335_YEAR` both at `0x0F`, but runtime code uses 7-byte bursts with year in byte 6; alarm year reconstruction assumes current century from current time; absence of IRQ clears alarm feature entirely.
