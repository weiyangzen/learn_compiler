# Research: sources/bpf-next/drivers/rtc/rtc-ds1305.c

Source group: `group-003143-e5a7a9f0c673`
Grouped report: `Docs/researches/groups/group-003143-e5a7a9f0c673_research.md`

## `sources/bpf-next/drivers/rtc/rtc-ds1305.c`
- Purpose: DS1305/DS1306 SPI RTC driver with time, one-day alarm, IRQ workqueue handling, trickle configuration, and NVRAM export.
- Important symbols/config: cached `ctrl[3]`, AM/PM conversion helpers `bcd2hour()`/`hour2bcd()`, ALM0-only alarm model, deferred IRQ ack in `ds1305_work()`, and NVRAM access through custom SPI messages.
- Dependencies/integration/risk notes: uses SPI, RTC ops lock, workqueue, optional platform data for trickle/1Hz behavior, and NVMEM; alarm handling intentionally restricts range to `alarm_offset_max = 24h`; IRQ clearing is not done in hardirq context, so workqueue/disable_irq sequencing is essential to correct behavior.
