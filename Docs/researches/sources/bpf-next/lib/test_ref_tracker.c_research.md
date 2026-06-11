# Research: sources/bpf-next/lib/test_ref_tracker.c

Source group: `group-003984-1a345d8979cb`
Grouped report: `Docs/researches/groups/group-003984-1a345d8979cb_research.md`

## `sources/bpf-next/lib/test_ref_tracker.c`
Purpose: small self-test for reference-tracker diagnostics, intentionally creating leaks and a double-free warning case.

Important symbols/configuration: the `TRT_ALLOC()` macro emits many distinct noinline allocation callsites so leak reports retain differentiated stack traces; `test_ref_tracker_timer_func()` allocates one tracker from timer context with `GFP_ATOMIC`; `test_ref_tracker_init()` frees trackers 2..19, frees tracker 2 again, and exits the directory with trackers 0 and 1 still live.

Dependencies/integration: uses `ref_tracker_dir_init/exit`, timers, atomics, and slab; module init performs all testing.

Risks: expected warnings are part of the test outcome. Consumers must interpret logs as success signals for diagnostics, not as ordinary failures.

Study notes: this file is best read as a trigger matrix for tracker reporting paths: normal alloc/free, timer-context alloc, double free, and leak-on-exit.
