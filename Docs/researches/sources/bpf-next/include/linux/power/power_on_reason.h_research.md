# Research: sources/bpf-next/include/linux/power/power_on_reason.h

Source group: `group-003802-8d7deb1463f2`
Grouped report: `Docs/researches/groups/group-003802-8d7deb1463f2_research.md`

## `sources/bpf-next/include/linux/power/power_on_reason.h`
Pure string constant header enumerating normalized textual power-on reasons (`REGULAR`, `RTC`, `WATCHDOG`, etc.). Integration role is lightweight shared vocabulary for reporting reset/wakeup causes. Study note: these are presentation strings, not enums, so consistency relies on exact string reuse.
