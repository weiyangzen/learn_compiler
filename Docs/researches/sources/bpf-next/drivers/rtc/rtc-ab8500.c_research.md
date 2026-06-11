# Research: sources/bpf-next/drivers/rtc/rtc-ab8500.c

Source group: `group-003142-085986ad7053`
Grouped report: `Docs/researches/groups/group-003142-085986ad7053_research.md`

## `sources/bpf-next/drivers/rtc/rtc-ab8500.c`
- Purpose: AB8500 PMIC RTC driver using minute-based alarm storage and a sysfs calibration interface.
- Important symbols: register arrays `ab8500_rtc_time_regs`/`ab8500_rtc_alarm_regs`; time/alarm ops; `ab8500_rtc_set_calibration`/`get_calibration`; sysfs attribute `rtc_calibration`; `rtc_alarm_handler`.
- Dependencies/config: depends on ABX500 register APIs, platform IRQ named `"ALARM"`, PM wake IRQ helpers, and sysfs group registration.
- Integration role: validates RTC supply, exposes time/alarm to the RTC core, provides hardware calibration via sysfs, and marks minute-resolution alarm capability with `RTC_FEATURE_ALARM_RES_MINUTE`.
- Risks/study notes: alarm precision is minute-level by design. Range handling uses `start_secs`/`set_start_time` in probe to shift hardware range to start at year 2000, so core offset/range logic from `interface.c` matters here.
