# Research: sources/bpf-next/tools/testing/selftests/user_events/ftrace_test.c

Source group: `group-004674-4264fa513ac2`
Grouped report: `Docs/researches/groups/group-004674-4264fa513ac2_research.md`

## `sources/bpf-next/tools/testing/selftests/user_events/ftrace_test.c`
Purpose: validates that user events integrate correctly with ftrace registration, enablement, writing, validation, and generated `print fmt`. Important symbols: `clear()` unregisters and deletes `__test_event`, `trace_bytes()` measures trace output growth, `write_events` and `write_empty_events` use `writev()` on `user_events_data`, `write_validator` checks `__rel_loc` bounds/null termination, and `check_print_fmt()` compares `format`-file `print fmt` strings. Integration role: verifies the full ftrace-facing behavior of user events, not just registration ABI. Risks/study notes: trace buffer size deltas are a coarse assertion; cleanup has to handle `EBUSY` until open references disappear.
