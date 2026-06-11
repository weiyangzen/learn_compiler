# Research: sources/bpf-next/drivers/rtc/rtc-spear.c

Source group: `group-003149-fc224202e5a8`
Grouped report: `Docs/researches/groups/group-003149-fc224202e5a8_research.md`

## `sources/bpf-next/drivers/rtc/rtc-spear.c`
- Purpose/integration: ST SPEAr MMIO RTC driver with BCD-packed date/time/alarm registers and wake-capable alarm IRQ.
- Key symbols/deps: `rtc_wait_not_busy()` and `is_write_complete()` mediate register write completion via status bits, `tm2bcd()/bcd2tm()` convert in-place, `spear_rtc_enable_interrupt()/disable_interrupt()` manage alarm IRQ mask; depends on clock, platform MMIO, IRQ, PM sleep.
- Risks/study notes: in-place `tm2bcd()` mutates caller-provided `rtc_time`, which is acceptable here but easy to misuse mentally; suspend/resume behavior diverges depending on wakeup capability and manually toggles clock/interrupt state.
