# Research: sources/bpf-next/drivers/rtc/rtc-at91sam9.c

Source group: `group-003142-085986ad7053`
Grouped report: `Docs/researches/groups/group-003142-085986ad7053_research.md`

## `sources/bpf-next/drivers/rtc/rtc-at91sam9.c`
- Purpose: implements RTC semantics using the AT91SAM9 RTT plus one backup register storing the base epoch offset.
- Important symbols: `sam9_rtc`; `gpbr_readl`/`gpbr_writel`; time/alarm ops; `at91_rtc_cache_events`; `at91_rtc_flush_events`; interrupt/suspend logic.
- Dependencies/config: needs RTT MMIO, a GPBR syscon specified via DT phandle `atmel,rtt-rtc-time-reg`, slow clock, and shared IRQ.
- Integration role: translates monotonically increasing RTT seconds plus stored base offset into wall-clock time, and likewise stores alarms as offset-adjusted RTT values.
- Risks/study notes: time is considered unset when the GPBR offset is zero, returning `-EILSEQ`. Setting time can move or disable an existing alarm depending on whether the new base jumps forward or backward past it.
