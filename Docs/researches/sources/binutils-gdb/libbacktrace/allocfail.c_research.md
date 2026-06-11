# Research: sources/binutils-gdb/libbacktrace/allocfail.c

Source group: `group-000508-9c2c02494b73`
Grouped report: `Docs/researches/groups/group-000508-9c2c02494b73_research.md`

## `sources/binutils-gdb/libbacktrace/allocfail.c`
- Negative test program for allocator robustness. It links against the instrumented allocator variant and exercises `backtrace_create_state` plus `backtrace_full` under controlled allocation failures.
- Important symbols: external test hooks `get_nr_allocs`, `set_fail_at_alloc`, `at_fail_alloc_p`; local callbacks `error_callback_full` and `callback_full`; global `state`/`failures` are expected from `testlib.h`.
- `error_callback_full` treats errors at the injected fail point as expected by clearing the fail trigger and returning without incrementing `callback_errors`; any other callback invocation counts as unexpected. This encodes the policy that allocation failure itself should not cascade into extra error reports.
- `main` has two modes: no argument prints total allocation count for a normal run; one argument injects failure at a specific allocation index. `BACKTRACE_SUPPORTED` gates whether the actual trace test runs.
- Integration role: `allocfail.sh` uses this binary as a probe over many allocation indices. The associated library in `Makefile.in` is `libbacktrace_instrumented_alloc.la`, so this file is tightly coupled to test-only allocator instrumentation.
- Risks/study notes: behavior depends on hidden testlib globals and the instrumented allocator implementation not shown here. The test is intentionally minimal: `callback_full` ignores frame contents, so it validates allocation-failure handling more than traceback accuracy.
