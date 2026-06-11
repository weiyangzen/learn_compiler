# Research: sources/bpf-next/tools/testing/selftests/timers/skew_consistency.c

Source group: `group-004673-bb9166e90079`
Grouped report: `Docs/researches/groups/group-004673-bb9166e90079_research.md`

## `sources/bpf-next/tools/testing/selftests/timers/skew_consistency.c`
Purpose: stress test for asynchronous `ADJ_FREQUENCY` changes while `./inconsistency-check` runs in a child. Important symbols: `fork()`, alternating `ppm = ±500`, `tx.modes = ADJ_FREQUENCY`, and the `waitpid(..., WNOHANG)` loop. Dependencies/integration: relies on external `inconsistency-check` plus `adjtimex()`. Risks/study notes: cleanup likely intends to reset frequency but writes `tx.offset = 0` instead of `tx.freq = 0`, so the visible reset code looks suspicious.
