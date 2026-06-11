# Research: sources/bpf-next/drivers/rtc/rtc-ftrtc010.c

Source group: `group-003144-d005dabcba3f`
Grouped report: `Docs/researches/groups/group-003144-d005dabcba3f_research.md`

## `sources/bpf-next/drivers/rtc/rtc-ftrtc010.c`
Purpose: Faraday/Gemini RTC driver that compensates for broken direct time registers by storing an offset in `FTRTC010_RTC_RECORD`. Important symbols: `ftrtc010_rtc_{read,set}_time()` recomputing true wall time from day/hour/min/sec plus offset, clock handles `pclk`/`extclk`, and probe-time range derivation from current hardware counters. Dependencies/integration: platform MMIO/IRQ resources, clocks, RTC core, OF matching. Risks/study notes: no real alarm handling despite an IRQ request; the IRQ handler is a no-op; registration uses `module_platform_driver_probe()` while the driver struct also contains `.probe`, which is redundant and worth double-checking.
