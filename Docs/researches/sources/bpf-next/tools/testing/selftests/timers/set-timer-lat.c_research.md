# Research: sources/bpf-next/tools/testing/selftests/timers/set-timer-lat.c

Source group: `group-004673-bb9166e90079`
Grouped report: `Docs/researches/groups/group-004673-bb9166e90079_research.md`

## `sources/bpf-next/tools/testing/selftests/timers/set-timer-lat.c`
Purpose: validates `timer_create`/`timer_settime` behavior across supported clocks, relative vs absolute timers, and periodic vs one-shot modes, with emphasis on “not early” firing and acceptable latency. Important symbols: `UNRESONABLE_LATENCY`, `clockstring()`, `sigalarm()`, `setup_timer()`, `do_timer()`, and `do_timer_oneshot()`; unsupported alarm clocks are treated as non-failures when `CAP_WAKE_ALARM` is missing. Dependencies/integration: POSIX timers, `SIGRTMAX`, `select()` for one-shot waiting, and `include/vdso/time64.h` for `NSEC_PER_SEC`. Risks/study notes: shared globals are signal-handler updated, typoed `UNRESONABLE_LATENCY` is harmless but notable, and the latency threshold is heuristic rather than architecture-calibrated.
