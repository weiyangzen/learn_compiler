# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/skip-inline.c

Source group: `group-000376-0a9abed76bce`
Grouped report: `Docs/researches/groups/group-000376-0a9abed76bce_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/skip-inline.c`
Purpose: skip-file/function behavior with inline functions. `foo()` is always-inline and calls external `bar()`, `main` drives both direct and stepped-over inline cases via `baz(foo())`, and `test_skip_file_and_function()` traverses local `test_skip`, external `skip1_*`, then aborts in `end_test_skip_file_and_function()`. Risk/study note: the differing control paths are there to exercise GDB’s skip logic for inline vs non-inline frames.
