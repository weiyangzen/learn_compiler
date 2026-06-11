# Research: sources/bpf-next/drivers/rtc/rtc-ep93xx.c

Source group: `group-003144-d005dabcba3f`
Grouped report: `Docs/researches/groups/group-003144-d005dabcba3f_research.md`

## `sources/bpf-next/drivers/rtc/rtc-ep93xx.c`
Purpose: RTC driver for the EP93xx embedded counter, with proc/sysfs visibility into software compensation registers. Important symbols: MMIO offsets `EP93XX_RTC_*`, `ep93xx_rtc_get_swcomp()`, `ep93xx_rtc_{read,set}_time()`, and the attribute group exposing `comp_preload`/`comp_delete`. Dependencies/integration: platform MMIO, RTC core, sysfs/procfs, OF matching. Risks/study notes: alarm/match hardware exists in the register map but is not surfaced; `set_time()` writes `secs + 1`, so the offset is hardware-specific and worth checking against documentation; the compensation values are read-only diagnostics here.
