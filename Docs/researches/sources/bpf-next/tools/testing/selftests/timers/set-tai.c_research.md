# Research: sources/bpf-next/tools/testing/selftests/timers/set-tai.c

Source group: `group-004673-bb9166e90079`
Grouped report: `Docs/researches/groups/group-004673-bb9166e90079_research.md`

## `sources/bpf-next/tools/testing/selftests/timers/set-tai.c`
Purpose: verifies that the TAI offset exposed via `adjtimex()` can be written and read back across offsets 1..60. Important symbols: `set_tai()` sets `tx.modes = ADJ_TAI` and writes `tx.constant`; `get_tai()` reads `tx.tai`. Dependencies/integration: depends on kernel `adjtimex` support and kselftest exit helpers. Risks/study notes: the test changes system-wide timekeeping state and does not restore the original TAI offset.
