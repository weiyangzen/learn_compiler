# Research: sources/bpf-next/tools/testing/selftests/timers/nsleep-lat.c

Source group: `group-004672-b7eb264ed04c`
Grouped report: `Docs/researches/groups/group-004672-b7eb264ed04c_research.md`

## `sources/bpf-next/tools/testing/selftests/timers/nsleep-lat.c`
Purpose: measures relative and absolute `clock_nanosleep()` latency across clocks. Important symbols are `UNRESONABLE_LATENCY`, `nanosleep_lat_test()`, and repeated checks over sleep intervals from 10ns up to 10s. Integration role: performance/latency companion to the functional nanosleep test. Risks/study notes: uses `ksft_finished()` instead of explicit pass/fail exit aggregation; results can be noisy on loaded systems.
