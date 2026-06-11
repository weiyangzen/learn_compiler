# Research: sources/bpf-next/tools/testing/selftests/timers/change_skew.c

Source group: `group-004672-b7eb264ed04c`
Grouped report: `Docs/researches/groups/group-004672-b7eb264ed04c_research.md`

## `sources/bpf-next/tools/testing/selftests/timers/change_skew.c`
Purpose: meta-test that changes frequency skew with `ADJ_FREQUENCY` and then runs other binaries (`raw_skew`, `inconsistency-check`, `nanosleep`) to detect fallout. Important symbols are `change_skew_test()`, ppm set `{0, 250, 500, -250, -500}`, and the initial `killall -9 ntpd`. Integration role: orchestration layer for cross-test validation under skew changes. Risks/study notes: strongly destructive and environment-specific; it assumes helper binaries exist in the current directory and may disrupt running time sync services.
