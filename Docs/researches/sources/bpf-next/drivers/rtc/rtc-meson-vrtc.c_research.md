# Research: sources/bpf-next/drivers/rtc/rtc-meson-vrtc.c

Source group: `group-003145-739cfba8003d`
Grouped report: `Docs/researches/groups/group-003145-739cfba8003d_research.md`

## `sources/bpf-next/drivers/rtc/rtc-meson-vrtc.c`
- Purpose: Virtual RTC/wakeup timer for Amlogic platforms that uses system real time for reads and a hardware relative wakeup register for suspend alarms.
- Important symbols/configuration: `alarm_time` stores absolute Unix time; suspend computes relative seconds until alarm and writes that to `io_alarm`; only `.read_time`, `.set_alarm`, and `.alarm_irq_enable` are implemented.
- Dependencies/integration: platform MMIO register, RTC core, PM suspend/resume callbacks, `ktime_get_real_ts64()`.
- Risks/study notes: no RTC hardware time persistence exists here; `enabled` flag is tracked but not consulted during suspend programming, only `alarm_time` is; past alarms log an error instead of arming hardware.
