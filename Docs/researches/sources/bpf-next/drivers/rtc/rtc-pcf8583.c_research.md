# Research: sources/bpf-next/drivers/rtc/rtc-pcf8583.c

Source group: `group-003147-7365bf9c4ab5`
Grouped report: `Docs/researches/groups/group-003147-7365bf9c4ab5_research.md`

## `sources/bpf-next/drivers/rtc/rtc-pcf8583.c`
- Purpose: legacy I2C RTC+RAM driver for `PCF8583`, handling a hardware calendar with only a 2-bit year field by storing the full year in RTC RAM.
- Important symbols/config: `pcf8583_get_datetime()` reads 6 calendar bytes; `CMOS_YEAR`/`CMOS_CHECKSUM` are RAM locations used to preserve the full year and checksum; control helpers manage STOP/HOLD bits.
- Dependencies: raw `i2c_transfer`/`i2c_master_send` rather than `regmap`; RTC core; device-private cached control byte.
- Integration role: `read_time()` repairs full-year state by comparing the RTC’s 2-bit year against the RAM copy; `set_time()` updates both the RTC date registers and the CMOS-style year/checksum shadow in RAM.
- Risks: correct year reconstruction depends on RTC RAM contents staying valid; if RAM is corrupted or uninitialized, full-year decoding can be wrong even when the date digits look plausible. No alarm or IRQ support is exposed.
- Study notes: this is a useful example of a driver compensating for hardware date-range limits in software, but the persistence format is driver-specific and not self-describing.
