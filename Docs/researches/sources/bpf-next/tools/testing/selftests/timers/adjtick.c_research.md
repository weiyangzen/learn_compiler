# Research: sources/bpf-next/tools/testing/selftests/timers/adjtick.c

Source group: `group-004672-b7eb264ed04c`
Grouped report: `Docs/researches/groups/group-004672-b7eb264ed04c_research.md`

## `sources/bpf-next/tools/testing/selftests/timers/adjtick.c`
Purpose: tests `adjtimex(ADJ_TICK)` by comparing expected ppm change against drift between `CLOCK_MONOTONIC` and `CLOCK_MONOTONIC_RAW`. Important symbols are `systick`, `get_monotonic_and_raw()`, `get_ppm_drift()`, and `check_tick_adj()`, which steps tick across a ±10% range. Integration role: destructive timing calibration test relying on raw clock behavior and temporary kernel time discipline changes. Risks/study notes: assumes no active NTP daemon; it resets tick/frequency afterward, but failures mid-run could leave transient state behind.
