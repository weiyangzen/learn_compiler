# Research: sources/bpf-next/drivers/rtc/rtc-max6902.c

Source group: `group-003145-739cfba8003d`
Grouped report: `Docs/researches/groups/group-003145-739cfba8003d_research.md`

## `sources/bpf-next/drivers/rtc/rtc-max6902.c`
- Purpose: SPI RTC driver for MAX6902 with burst read and per-register writes.
- Important symbols/configuration: odd-numbered register map, read/write determined by address MSB, separate century register, explicit write-protect control register handling.
- Dependencies/integration: SPI mode 3, RTC core.
- Risks/study notes: `set_time()` mutates caller-visible `dt->tm_year` by adding 1900 in place; write operations ignore return values from intermediate `max6902_set_reg()` calls except final control write; weekday is written/read without `+/-1` normalization.
