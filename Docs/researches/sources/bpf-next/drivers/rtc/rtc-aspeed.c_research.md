# Research: sources/bpf-next/drivers/rtc/rtc-aspeed.c

Source group: `group-003142-085986ad7053`
Grouped report: `Docs/researches/groups/group-003142-085986ad7053_research.md`

## `sources/bpf-next/drivers/rtc/rtc-aspeed.c`
- Purpose: very small ASPEED RTC driver exposing only time read/set for AST2400/2500/2600.
- Important symbols: `aspeed_rtc_read_time`, `aspeed_rtc_set_time`, `RTC_UNLOCK`, `RTC_ENABLE`.
- Dependencies/config: plain MMIO + platform device + DT compatible matching.
- Integration role: reads packed time/year registers, handles controller unlock/relock for writes, and sets a broad range from 1900 to year 3199.
- Risks/study notes: no alarm or offset support. Read path refuses service when the RTC enable bit is clear, and write path implicitly enables the RTC after programming.
