# Research: sources/bpf-next/drivers/rtc/rtc-da9055.c

Source group: `group-003143-e5a7a9f0c673`
Grouped report: `Docs/researches/groups/group-003143-e5a7a9f0c673_research.md`

## `sources/bpf-next/drivers/rtc/rtc-da9055.c`
- Purpose: Dialog DA9055 PMIC RTC driver with alarm, PM suspend handling, and platform-data-based reset-mode configuration.
- Important symbols/config: `da9055_rtc_device_init()` enables RTC/crystal and sets power-down/reset-mode behavior; alarm state is cached in `alarm_enable`; IRQ handler disables alarm before reporting `RTC_AF`.
- Dependencies/integration/risk notes: relies on DA9055 core/reg helpers and optional `da9055_pdata`; no range checks in `set_time()`, unlike DA9052; suspend/resume/freeze paths intentionally gate the alarm depending on wakeup policy, so PM behavior is a key integration concern.
