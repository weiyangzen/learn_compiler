# Research: sources/bpf-next/include/trace/events/alarmtimer.h

Source group: `group-003854-5764cbd91d44`
Grouped report: `Docs/researches/groups/group-003854-5764cbd91d44_research.md`

## `sources/bpf-next/include/trace/events/alarmtimer.h`
- Purpose: tracepoints for alarmtimer activity, especially suspend alarm selection and generic alarm start/cancel/fire events.
- Important symbols/configuration: exports alarm type enums and `show_alarm_type()` formatter. `alarmtimer_suspend` exists only under `CONFIG_RTC_CLASS`. `DECLARE_EVENT_CLASS(alarm_class)` is reused by `alarmtimer_fired`, `alarmtimer_start`, and `alarmtimer_cancel`.
- Dependencies/integration: depends on `linux/alarmtimer.h`, `linux/rtc.h`, and `linux/tracepoint.h`. Trace data is pulled from `struct alarm` and its timer node expiration fields.
- Risks/study notes: the alarm type print helper treats types as bit flags by shifting `1 << type`; that matches the formatter API but is easy to misread. Suspend tracing is conditionally compiled, so consumers cannot assume event presence across configs.
