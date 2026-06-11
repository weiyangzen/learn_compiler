# Research: sources/bpf-next/arch/arm/mach-footbridge/isa-rtc.c

Source group: `group-000698-d21abe143720`
Grouped report: `Docs/researches/groups/group-000698-d21abe143720_research.md`

## `sources/bpf-next/arch/arm/mach-footbridge/isa-rtc.c`
- Purpose: RTC probe/setup for ISA MC146818-style hardware.
- Important symbols: `isa_rtc_init()`, CMOS register programming for divider and 24-hour mode.
- Dependencies/integration/risk: only light initialization and battery warning; assumes direct ISA RTC presence and does not register devices itself.
