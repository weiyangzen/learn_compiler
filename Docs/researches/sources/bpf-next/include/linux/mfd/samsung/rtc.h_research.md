# Research: sources/bpf-next/include/linux/mfd/samsung/rtc.h

Source group: `group-003780-4aef389a097d`
Grouped report: `Docs/researches/groups/group-003780-4aef389a097d_research.md`

## `sources/bpf-next/include/linux/mfd/samsung/rtc.h`
Shared Samsung RTC register/bit definitions spanning older S5M devices, S2MPS parts, and newer S2MPG10. Important symbols are the per-family register enums, RTC/alarm status bits, update-request bits, 12/24-hour flags, and watchdog/sudden-power-loss related fields like WTSR/SMPL. Integration role is glue for RTC drivers and PMIC reset logic; risk comes from family-specific update semantics (`AUDR`, `WUDR`, `RUDR`) that look similar but differ by chip.
