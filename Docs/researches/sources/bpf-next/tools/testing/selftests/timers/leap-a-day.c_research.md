# Research: sources/bpf-next/tools/testing/selftests/timers/leap-a-day.c

Source group: `group-004672-b7eb264ed04c`
Grouped report: `Docs/researches/groups/group-004672-b7eb264ed04c_research.md`

## `sources/bpf-next/tools/testing/selftests/timers/leap-a-day.c`
Purpose: stress test leap second insertion/deletion by repeatedly scheduling a leap every day, optionally jumping time close to midnight to accelerate transitions. Important symbols are `clear_time_state()`, `sigalarm()`, `test_hrtimer_failure()`, toggling `STA_INS`/`STA_DEL`, and optional `CLOCK_TAI` display mode. Integration role: destructive leap-second behavior exerciser with both timer and adjtimex state-machine coverage. Risks/study notes: very invasive, repeatedly sets system time and NTP state; comments explicitly warn about disruption.
