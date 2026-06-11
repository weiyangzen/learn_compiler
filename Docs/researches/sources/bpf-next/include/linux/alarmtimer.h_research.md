# Research: sources/bpf-next/include/linux/alarmtimer.h

Source group: `group-003740-b31128684163`
Grouped report: `Docs/researches/groups/group-003740-b31128684163_research.md`

## `sources/bpf-next/include/linux/alarmtimer.h`
- Purpose: kernel alarm-timer API layered over hrtimers and timerqueues, with RTC backing for wakeup-capable alarms.
- Important symbols/configuration: `enum alarmtimer_type`, state flags, `struct alarm`, lifecycle helpers (`alarm_init`, `alarm_start*`, `alarm_restart`, `alarm_cancel`), forward helpers, and `alarmtimer_get_rtcdev()` under `CONFIG_RTC_CLASS`.
- Dependencies/integration: depends on hrtimer, timerqueue, timekeeping, and optional RTC class support.
- Risks: the callback signature receives current time but no explicit locking context is documented here; alarm state management is flag-based.
- Study notes: `ALARM_REALTIME_FREEZER` and `ALARM_BOOTTIME_FREEZER` are trace-only enum values, not valid user-facing timer types.
