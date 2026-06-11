# Research: sources/bpf-next/drivers/rtc/rtc-ma35d1.c

Source group: `group-003145-739cfba8003d`
Grouped report: `Docs/researches/groups/group-003145-739cfba8003d_research.md`

## `sources/bpf-next/drivers/rtc/rtc-ma35d1.c`
- Purpose: Nuvoton MA35D1 RTC MMIO driver with BCD time/alarm support and wake-capable IRQ.
- Important symbols/configuration: init handshake via `RTC_INIT_MAGIC_CODE` and `RTC_INIT_ACTIVE`; alarm interrupt enable/status bits `RTC_INTEN_ALMIEN` and `RTC_INTSTS_ALMIF`; 2000..2099 RTC range.
- Dependencies/integration: platform MMIO/IRQ, DT clock lookup, RTC core, legacy platform suspend/resume callbacks enabling IRQ wake.
- Risks/study notes: interrupt handler only reports alarm events even though status register exposes more causes; probe enables clock but does not show matching disable path on error/remove; `read_time()` uses repeated register reads to avoid torn `TIME/CAL` snapshots.
