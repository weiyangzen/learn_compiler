# Research: sources/bpf-next/tools/testing/selftests/rtc/rtctest.c

Source group: `group-004666-2d76afdbae23`
Grouped report: `Docs/researches/groups/group-004666-2d76afdbae23_research.md`

## `sources/bpf-next/tools/testing/selftests/rtc/rtctest.c`
Purpose: kselftest harness for Linux RTC devices, covering time reads, update interrupts, and both legacy alarm (`RTC_ALM_*`) and wake-alarm (`RTC_WKALM_*`) ioctls against `/dev/rtc0` or a CLI-supplied device. Key symbols: `FIXTURE(rtc)` with `fd`, `get_rtc_alarm_state()`, `rtc_time_to_timestamp()`, `nanosleep_with_retries()`, and multiple `TEST_F[_TIMEOUT]` cases; configuration constants bound loop duration and alarm deltas. Dependencies/integration: relies on `<linux/rtc.h>`, `kselftest_harness.h`, blocking `read()/select()/ioctl()` behavior, and skips on missing device or unsupported features. Risks/study notes: wall-clock timing makes minute/alarm tests inherently slow and somewhat environment-sensitive; `mktime()/timegm()` conversions assume sane RTC values and the tests intentionally distinguish “unsupported feature” from “kernel regression” via `RTC_PARAM_GET`.
