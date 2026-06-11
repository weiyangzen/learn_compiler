# Research: sources/bpf-next/drivers/rtc/rtc-cmos.c

Source group: `group-003143-e5a7a9f0c673`
Grouped report: `Docs/researches/groups/group-003143-e5a7a9f0c673_research.md`

## `sources/bpf-next/drivers/rtc/rtc-cmos.c`
- Purpose: full-featured PC-style MC146818/CMOS RTC driver spanning plain timekeeping, alarms, ACPI/HPET glue, NVRAM export, suspend/poweroff wake handling, and proc/sysfs-style RTC interfaces.
- Important symbols/config: global singleton `cmos_rtc`, heavy use of `rtc_lock`, `mc146818_*` helpers, optional ACPI fixed-event path (`use_acpi_alarm`), optional HPET emulation, alarm validation based on hardware capability (`day_alrm`, `mon_alrm`, `century`), and NVRAM accessors offset from `NVRAM_OFFSET`.
- Dependencies/integration/risk notes: integrates with platform/OF/ACPI, legacy CMOS register API, HPET hooks, NVMEM, PM ops, and direct IRQ handling; correctness depends on strict lock discipline around every `CMOS_READ`/`CMOS_WRITE`; this file carries the largest behavioral surface and the most platform-specific corner cases, especially around suspend/resume, BIOS interference, ACPI fixed RTC events, and alarm restoration.
