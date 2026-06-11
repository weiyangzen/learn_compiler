# Research: sources/bpf-next/drivers/rtc/rtc-goldfish.c

Source group: `group-003144-d005dabcba3f`
Grouped report: `Docs/researches/groups/group-003144-d005dabcba3f_research.md`

## `sources/bpf-next/drivers/rtc/rtc-goldfish.c`
Purpose: RTC/alarm driver for the Goldfish virtual timer block used by Android emulators. Important symbols: split 64-bit time/alarm registers `TIMER_*`, `goldfish_rtc_{read,set}_time()`, `goldfish_rtc_{read,set}_alarm()`, and IRQ acknowledgement through `TIMER_CLEAR_INTERRUPT`. Dependencies/integration: goldfish I/O helpers, platform IRQ, RTC core, OF matching. Risks/study notes: 64-bit register pairs are read without a latch/retry sequence, so rollover races are possible; canceling alarms depends on `TIMER_ALARM_STATUS`; probe hard-fails without an IRQ instead of downgrading alarm support.
