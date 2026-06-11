# Research: sources/bpf-next/drivers/rtc/rtc-m41t94.c

Source group: `group-003145-739cfba8003d`
Grouped report: `Docs/researches/groups/group-003145-739cfba8003d_research.md`

## `sources/bpf-next/drivers/rtc/rtc-m41t94.c`
- Purpose: SPI RTC driver for ST M41T94 with basic time read/write.
- Important symbols/configuration: stop/halt bits `M41T94_BIT_STOP` and `M41T94_BIT_HALT`; century enable/bit encoding in hour register (`CEB`/`CB`).
- Dependencies/integration: SPI core and RTC core.
- Risks/study notes: `read_time()` clears halt/stop bits opportunistically before reading; century interpretation treats either `CB` set or `CEB` cleared as years >= 2000; no explicit error checking on per-register reads after initial stop/halt clearing.
