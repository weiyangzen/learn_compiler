# Research: sources/bpf-next/drivers/rtc/rtc-ds1347.c

Source group: `group-003143-e5a7a9f0c673`
Grouped report: `Docs/researches/groups/group-003143-e5a7a9f0c673_research.md`

## `sources/bpf-next/drivers/rtc/rtc-ds1347.c`
- Purpose: SPI RTC driver for DS1347 with burst time read/write and very large supported year range.
- Important symbols/config: sparse register map accessed through regmap with `read_flag_mask = 0x80`, burst register `DS1347_CLOCK_BURST`, separate century register, and status bits `DS1347_NEOSC_BIT`/`DS1347_OSF_BIT`.
- Dependencies/integration/risk notes: SPI mode 3, regmap write-access table, RTC range `0000-9999`; `read_time()` loops until burst seconds match a fresh seconds read for consistency; file is intentionally minimal with no alarm/NVRAM/IRQ support.
