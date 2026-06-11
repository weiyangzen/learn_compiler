# Research: sources/bpf-next/arch/sh/include/cpu-sh4/cpu/rtc.h

Source group: `group-000878-7d2721c32216`
Grouped report: `Docs/researches/groups/group-000878-7d2721c32216_research.md`

## `sources/bpf-next/arch/sh/include/cpu-sh4/cpu/rtc.h`
- Purpose/key symbols: SH-4 RTC traits: register width selection by subtype, inverted-bit quirk flag, and default 4-digit-year capability.
- Dependencies/integration/risks: Driver code must account for the SH7750/7750S inverted-bit bug via `RTC_BIT_INVERTED`.
