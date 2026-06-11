# Research: sources/bpf-next/include/trace/events/rtc.h

Source group: `group-003858-9da4b32a80a5`
Grouped report: `Docs/researches/groups/group-003858-9da4b32a80a5_research.md`

## `sources/bpf-next/include/trace/events/rtc.h`
Purpose: traces RTC time/alarm operations, periodic/alarm IRQ configuration, offset handling, and RTC timer queue activity. Important symbols/configuration: shared classes model `(secs, err)`, `(offset, err)`, and timer state (`timer`, `expires`, `period`), then instantiate `rtc_set_time`, `rtc_read_time`, `rtc_set_alarm`, `rtc_read_alarm`, `rtc_set_offset`, `rtc_read_offset`, `rtc_timer_enqueue`, `rtc_timer_dequeue`, and `rtc_timer_fired`; standalone events cover IRQ frequency/state and alarm IRQ enable. Dependencies: `linux/rtc.h` and `linux/tracepoint.h`. Integration role: compact RTC observability for both wall-clock operations and software timer management. Risks/study notes: there is no device identifier in the payload, so multi-RTC systems need external correlation.
