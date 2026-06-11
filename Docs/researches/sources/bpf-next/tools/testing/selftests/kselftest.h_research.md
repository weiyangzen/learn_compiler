# Research: sources/bpf-next/tools/testing/selftests/kselftest.h

Source group: `group-004621-0eb36ac0bd3b`
Grouped report: `Docs/researches/groups/group-004621-0eb36ac0bd3b_research.md`

## `sources/bpf-next/tools/testing/selftests/kselftest.h`
- Purpose: low-level C helper API for emitting TAP/KTAP-style kselftest results and managing pass/fail/skip counters.
- Important symbols: exit codes `KSFT_*`, counters `ksft_cnt`, planning/output functions `ksft_print_header()`, `ksft_set_plan()`, result reporters `ksft_test_result_*`, exit helpers `ksft_exit_*`, `ksft_finished()`, `ksft_min_kernel_version()`.
- Dependencies/config: standard C library headers; portable enough to be used by simple selftests that do not use the richer harness.
- Integration role: foundational reporting API used by many C selftests in this manifest (`msgque.c`, `ir_loopback.c`, `kcmp_test.c`).
- Risks: `ksft_print_dbg_msg()` forwards a `va_list` into `ksft_print_msg()` incorrectly instead of using a `v` variant, so debug output formatting is broken. Global static state is process-wide, which matters if code forks after buffered output.
- Study notes: counters distinguish pass/fail/xfail/xpass/skip/error, but many selftests only use pass/fail/skip.
