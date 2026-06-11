# Research: sources/bpf-next/include/linux/rtc.h

Source group: `group-003808-17c3880adc80`
Grouped report: `Docs/researches/groups/group-003808-17c3880adc80_research.md`

## `sources/bpf-next/include/linux/rtc.h`
Purpose: core RTC subsystem API covering time conversion helpers, class ops, rtc device/timer state, IRQ delivery, device registration, alarms, offsets, and optional nvmem/sysfs hooks. Important symbols: `struct rtc_class_ops`, `struct rtc_timer`, `struct rtc_device`, timestamp constants, `rtc_read_time/set_time`, alarm and IRQ helpers, and `rtc_timer_*()` APIs.
Dependencies/integration: central header for RTC drivers and core, using device model, cdev, workqueues, timerqueue/hrtimer, NVMEM, and UAPI `linux/rtc.h`. Risks/study notes: `rtc_device` is state-heavy and mixes locking, IRQ state, alarm emulation, and time-range metadata; `set_offset_nsec` comments explain tricky bus/RTC scheduling assumptions that matter for driver correctness.
