# Research: sources/bpf-next/drivers/rtc/rtc-nct6694.c

Source group: `group-003146-5d99e4037694`
Grouped report: `Docs/researches/groups/group-003146-5d99e4037694_research.md`

## `sources/bpf-next/drivers/rtc/rtc-nct6694.c`
- Purpose: RTC driver layered on the NCT6694 USB/MFD command protocol rather than direct MMIO/I2C register access.
- Important symbols: packed protocol structs `nct6694_rtc_time/alarm/status`, `union nct6694_rtc_msg`, static command headers for TIME/ALARM/STATUS, `nct6694_{read,write}_msg()` usage.
- Dependencies/integration: child platform device of the `nct6694` MFD, IRQ mapping from an irqdomain, RTC core, wakeup initialized with `devm_device_init_wakeup()`.
- Risks: single shared `msg` buffer is reused by all ops and IRQ handling with no driver-local mutex; `alarm_irq_enable()` updates `sts->irq_en` without first reading current hardware state, so stale cached bits could be written back; alarm enable/pending fields are treated as raw protocol bytes.
- Study notes: IRQ handler clears pending status by writing a STATUS message with `irq_pend = NCT6694_RTC_IRQ_STS`; supported time range is fixed to 2000-2099.
