# Research: sources/bpf-next/drivers/rtc/rtc-da9052.c

Source group: `group-003143-e5a7a9f0c673`
Grouped report: `Docs/researches/groups/group-003143-e5a7a9f0c673_research.md`

## `sources/bpf-next/drivers/rtc/rtc-da9052.c`
- Purpose: Dialog DA9052 PMIC RTC driver with alarm support and battery-charge setup.
- Important symbols/config: group read/write of contiguous PMIC registers, retry loops (`DA9052_GET_TIME_RETRIES`) with double-read consistency checks, 2000-2063 year range enforcement, and minute-resolution alarm normalization in `da9052_set_alarm()`.
- Dependencies/integration/risk notes: depends on DA9052 MFD accessors plus IRQ framework; `probe()` programs backup-battery charging and disables tick mode; alarm code mutates the caller’s `rtc_time` to round seconds up to the next minute, which is behaviorally important when studying user-visible alarm semantics.
