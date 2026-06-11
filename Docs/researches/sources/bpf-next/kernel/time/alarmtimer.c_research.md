# Research: sources/bpf-next/kernel/time/alarmtimer.c

Source group: `group-003938-a1211d7015fb`
Grouped report: `Docs/researches/groups/group-003938-a1211d7015fb_research.md`

## `sources/bpf-next/kernel/time/alarmtimer.c`
- Purpose: wraps `hrtimer` with suspend-aware wakeup behavior. Active alarms live in per-type `alarm_base` timerqueues and, when `CONFIG_RTC_CLASS` is enabled, suspend code programs an RTC alarm so suspend can be interrupted by the earliest pending alarm.
- Important symbols/config:
  - `alarm_bases[ALARM_NUMTYPE]`: per alarm type state with lock, `timerqueue_head`, time readers, and backing `clockid_t`.
  - Exported API: `alarm_init()`, `alarm_start()`, `alarm_start_relative()`, `alarm_restart()`, `alarm_try_to_cancel()`, `alarm_cancel()`, `alarm_forward()`, `alarm_forward_now()`, `alarm_expires_remaining()`, `alarmtimer_get_rtcdev()`.
  - `CONFIG_POSIX_TIMERS`: exposes `alarm_clock` (`struct k_clock`) for `CLOCK_REALTIME_ALARM` / `CLOCK_BOOTTIME_ALARM`, plus `clock_nanosleep()` support and restart-block handling.
  - `CONFIG_RTC_CLASS`: RTC device discovery via class interface, suspend/resume hooks, `rtctimer` programming, module ref pinning on selected RTC.
- Dependencies/integration:
  - Built directly on `hrtimer`, `timerqueue`, RTC core, PM wakeup APIs, and POSIX timer core (`k_itimer`, `common_timer_*`).
  - Uses time namespaces for absolute alarm sleep conversion (`timens_ktime_to_host`) and namespace-aware reads (`get_timespec` callbacks).
  - Registers a platform driver/device pair named `"alarmtimer"` only to hook PM suspend/resume.
- Risks/study notes:
  - Queue state is duplicated between `alarm->state` and the embedded `hrtimer`; correctness depends on taking `base->lock` around both queue and hrtimer operations.
  - Suspend path only arms the earliest pending alarm and rejects suspend for near-term expiries (`< 2s`) with `-EBUSY`.
  - Freezer-specific state (`freezer_delta`, `freezer_expires`, `freezer_alarmtype`) is a separate side channel for restartable alarm sleeps during task freezing.
