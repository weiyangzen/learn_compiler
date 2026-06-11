# Research: sources/bpf-next/drivers/rtc/rtc-rv3029c2.c

Source group: `group-003148-cea3b36bf1f3`
Grouped report: `Docs/researches/groups/group-003148-cea3b36bf1f3_research.md`

## `sources/bpf-next/drivers/rtc/rtc-rv3029c2.c`
Shared regmap driver for Micro Crystal RV-3029 (I2C) and RV-3049 (SPI), with common RTC/alarm logic, EEPROM access, optional hwmon temperature support, trickle-charger configuration, and battery-backed nvmem. Key implementation pieces are the EEPROM gatekeeping helpers (`rv3029_eeprom_enter/exit/busywait`), the hole-aware `regmap_access_table`, bus-specific probes feeding a common `rv3029_probe()`, and hwmon sysfs that programs thermometer cadence through EEPROM bits. Risks/study notes: alarm programming sets all `AE_x` enable bits and writes full date fields, there is no frequency-offset API in this file, and EEPROM access is deliberately blocked under low-voltage conditions.
