# Research: sources/bpf-next/drivers/rtc/rtc-pl030.c

Source group: `group-003147-7365bf9c4ab5`
Grouped report: `Docs/researches/groups/group-003147-7365bf9c4ab5_research.md`

## `sources/bpf-next/drivers/rtc/rtc-pl030.c`
- Purpose: minimal AMBA RTC driver for ARM PrimeCell `PL030`, exposing current time and a simple match register as alarm storage.
- Important symbols/config: `RTC_DR`, `RTC_MR`, `RTC_LR`, `RTC_CR`; `pl030_set_time()` writes `RTC_LR` with `+1 second` because the load register takes effect on the next 1 Hz edge.
- Dependencies: AMBA bus, direct MMIO, classic `request_irq/free_irq`, RTC core.
- Integration role: `probe()` requests AMBA regions, maps the block, clears control/EOI, registers an IRQ, and exposes read/set time plus read/set alarm in `pl030_ops`.
- Risks: the IRQ handler only acknowledges `RTC_EOI`; it never calls `rtc_update_irq()`, and the RTC ops do not implement `alarm_irq_enable`, so this is effectively storage for a match value rather than a full alarm/wakeup integration.
- Study notes: the `+1 second` write compensation is the main hardware nuance. Everything else is intentionally bare-bones.
