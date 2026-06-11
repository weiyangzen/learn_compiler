# Research: sources/bpf-next/drivers/rtc/rtc-ab-b5ze-s3.c

Source group: `group-003142-085986ad7053`
Grouped report: `Docs/researches/groups/group-003142-085986ad7053_research.md`

## `sources/bpf-next/drivers/rtc/rtc-ab-b5ze-s3.c`
- Purpose: Abracon AB-RTCMC-B5ZE-S3 I2C RTC/alarm driver with dual alarm strategy: hardware minute-granularity alarm or Timer A watchdog for short second-granularity alarms.
- Important symbols: `abb5zes3_rtc_data`; `_abb5zes3_rtc_read_time`; `abb5zes3_rtc_set_time`; `_abb5zes3_rtc_set_alarm`; `_abb5zes3_rtc_set_timer`; `abb5zes3_rtc_check_setup`; `_abb5zes3_rtc_interrupt`; `rtc_ops`.
- Dependencies/config: uses `regmap`, I2C, BCD helpers, optional IRQ/wakeup, and OF matching.
- Integration role: validates chip identity, normalizes startup register state, exposes RTC time/alarm to the core, and handles battery-low plus alarm/timer interrupts.
- Risks/study notes: the driver keeps software state `timer_alarm` to remember which alarm mechanism is active; read/enable paths depend on it staying synchronized with hardware. Hardware alarm lacks year/month fields, so month rollover is reconstructed in software. Probe setup clears and rewrites several control registers aggressively.
