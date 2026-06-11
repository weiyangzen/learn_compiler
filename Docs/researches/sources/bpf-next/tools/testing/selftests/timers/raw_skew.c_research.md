# Research: sources/bpf-next/tools/testing/selftests/timers/raw_skew.c

Source group: `group-004672-b7eb264ed04c`
Grouped report: `Docs/researches/groups/group-004672-b7eb264ed04c_research.md`

## `sources/bpf-next/tools/testing/selftests/timers/raw_skew.c`
Purpose: measures drift between `CLOCK_MONOTONIC` and `CLOCK_MONOTONIC_RAW` and compares it to kernel-reported adjtimex frequency. Important symbols are `get_monotonic_and_raw()`, 120-second measurement interval, `shift_right()` for signed scaling, and skip logic when external clock adjustment is detected. Integration role: foundational time-discipline correctness test, also used indirectly by other skew/frequency tests. Risks/study notes: long runtime and dependence on a quiet timing environment make it more of a lab/extended selftest than a quick smoke test.
