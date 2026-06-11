# Research: sources/bpf-next/tools/testing/selftests/timers/nanosleep.c

Source group: `group-004672-b7eb264ed04c`
Grouped report: `Docs/researches/groups/group-004672-b7eb264ed04c_research.md`

## `sources/bpf-next/tools/testing/selftests/timers/nanosleep.c`
Purpose: ensures `clock_nanosleep()` does not return early for many clockids and correctly reports remaining time when interrupted. Important symbols are `nanosleep_test()`, `nanosleep_test_remaining()`, `UNSUPPORTED`, and the skip of cputime clocks. Integration role: broad API correctness test across absolute and relative sleep modes. Risks/study notes: uses actual signal/timer interruption for remaining-time checks; unsupported clocks are treated as skips, not failures.
