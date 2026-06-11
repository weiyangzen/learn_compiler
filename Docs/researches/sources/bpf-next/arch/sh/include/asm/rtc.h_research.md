# Research: sources/bpf-next/arch/sh/include/asm/rtc.h

Source group: `group-000878-7d2721c32216`
Grouped report: `Docs/researches/groups/group-000878-7d2721c32216_research.md`

## `sources/bpf-next/arch/sh/include/asm/rtc.h`
- Purpose/key symbols: SH RTC platform capability wrapper. Adds `RTC_CAP_4_DIGIT_YEAR`, `sh_rtc_platform_info`, and then defers to CPU-family RTC definitions.
- Dependencies/integration/risks: Integration is through per-CPU `cpu/rtc.h` constants. Capability exposure affects driver feature decisions.
