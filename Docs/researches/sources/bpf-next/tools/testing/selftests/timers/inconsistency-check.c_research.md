# Research: sources/bpf-next/tools/testing/selftests/timers/inconsistency-check.c

Source group: `group-004672-b7eb264ed04c`
Grouped report: `Docs/researches/groups/group-004672-b7eb264ed04c_research.md`

## `sources/bpf-next/tools/testing/selftests/timers/inconsistency-check.c`
Purpose: repeatedly samples selected clocks to detect backwards time movement or ordering inconsistencies. Important symbols are `CALLS_PER_LOOP`, `in_order()`, `consistency_test()`, and CLI options `-t` runtime / `-c` clockid. Integration role: general-purpose time monotonicity regression test reused by other meta-tests. Risks/study notes: failure output is intentionally verbose and prints the inconsistent window; it skips unsupported clocks rather than failing.
