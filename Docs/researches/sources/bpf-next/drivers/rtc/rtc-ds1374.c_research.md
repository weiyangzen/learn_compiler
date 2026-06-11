# Research: sources/bpf-next/drivers/rtc/rtc-ds1374.c

Source group: `group-003143-e5a7a9f0c673`
Grouped report: `Docs/researches/groups/group-003143-e5a7a9f0c673_research.md`

## `sources/bpf-next/drivers/rtc/rtc-ds1374.c`
- Purpose: DS1374 I2C RTC driver with decrementing alarm support and optional watchdog mode selected by Kconfig.
- Important symbols/config: raw 24/32-bit SMBus block read/write helpers, status/control bit handling in `ds1374_check_rtc_status()`, mutex-protected alarm paths, IRQ-to-workqueue deferral, and watchdog ops under `CONFIG_RTC_DRV_DS1374_WDT`.
- Dependencies/integration/risk notes: behavior changes materially when watchdog support is enabled because RTC alarm ops are compiled out; alarm programming uses a relative countdown (`WDALM`) rather than absolute comparator and compensates for past/racy timestamps by coercing to “soonest possible”; remove path coordinates `exiting`, mutex, IRQ free, and work cancellation to avoid re-enabling freed IRQs.
