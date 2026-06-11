# Research: sources/bpf-next/drivers/rtc/rtc-max6916.c

Source group: `group-003145-739cfba8003d`
Grouped report: `Docs/researches/groups/group-003145-739cfba8003d_research.md`

## `sources/bpf-next/drivers/rtc/rtc-max6916.c`
- Purpose: SPI RTC driver for MAX6916 with burst time read/write and basic chip initialization.
- Important symbols/configuration: burst opcode `MAX6916_CLOCK_BURST`, status/control register setup in probe, accepted year range 2000..2099.
- Dependencies/integration: SPI mode 3, RTC core.
- Risks/study notes: probe unconditionally disables write protect and rewrites status bits; `set_time()` rejects years outside `tm_year` 100..199; no alarm, NVRAM, or PM support is exposed.
