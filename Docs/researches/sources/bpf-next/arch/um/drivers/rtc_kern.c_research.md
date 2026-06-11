# Research: sources/bpf-next/arch/um/drivers/rtc_kern.c

Source group: `group-000897-8b057a32112a`
Grouped report: `Docs/researches/groups/group-000897-8b057a32112a_research.md`

## `sources/bpf-next/arch/um/drivers/rtc_kern.c`
Purpose: UML RTC platform driver integrating wake alarms with both normal execution and time-travel mode.

Important symbols/configuration: `uml_rtc_read_time()` uses `read_persistent_clock64`; `uml_rtc_alarm_irq_enable()` maps RTC alarms to timerfd or time-travel events; `uml_rtc_interrupt()` clears alarm state, wakes the system, and emits `RTC_IRQF | RTC_AF`; probe allocates/registers the RTC and enables wakeup.

Dependencies/integration: depends on `rtc_user.c` helpers, platform bus, power-management wake APIs, and optional `CONFIG_UML_TIME_TRAVEL_SUPPORT`.

Risks/study notes: alarm enable logic computes `secs = uml_rtc_alarm_time - ts.tv_sec` in unsigned arithmetic; past alarms could underflow into a huge delay if not guarded elsewhere. Device registration is split into driver registration plus manual platform-device allocation.
