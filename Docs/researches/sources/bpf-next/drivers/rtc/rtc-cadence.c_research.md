# Research: sources/bpf-next/drivers/rtc/rtc-cadence.c

Source group: `group-003143-e5a7a9f0c673`
Grouped report: `Docs/researches/groups/group-003143-e5a7a9f0c673_research.md`

## `sources/bpf-next/drivers/rtc/rtc-cadence.c`
- Purpose: Cadence platform RTC driver with time/calendar registers, alarm support, IRQ delivery, and clock validation.
- Important symbols/config: register map split between time/calendar/alarm/status; `cdns_rtc_set_enabled()` gates RTC writes; `cdns_rtc_set_time()` and `cdns_rtc_set_alarm()` retry up to `CDNS_RTC_MAX_REGS_TRIES` until validity bits in `STSR` are set; reference clock must be exactly 1 Hz or 100 Hz.
- Dependencies/integration/risk notes: depends on platform MMIO, two clocks (`pclk`, `ref_clk`), IRQ, PM wake, and RTC class; range is explicitly `1900-2999`; read path treats disabled RTC as invalid, and retry loops surface hardware write-validation semantics that are central to understanding failures.
