# Research: sources/bpf-next/tools/testing/selftests/timers/rtcpie.c

Source group: `group-004673-bb9166e90079`
Grouped report: `Docs/researches/groups/group-004673-bb9166e90079_research.md`

## `sources/bpf-next/tools/testing/selftests/timers/rtcpie.c`
Purpose: kselftest for RTC periodic interrupt delivery and timing bounds, using `/dev/rtc0` by default and allowing an alternate device path. Important symbols: `default_rtc`, `RTC_IRQP_READ/SET`, `RTC_PIE_ON/OFF`, and the 10% tolerance check based on `timersub()` around blocking `read()`. Dependencies/integration: Linux RTC ioctls plus `kselftest.h`; it exercises the RTC class driver path after PIE moved to hrtimers. Risks/study notes: root-only higher rates are avoided here, unsupported RTCs are skipped or exit early, and failure handling restores `old_pie_rate` only through the `done:` path.
