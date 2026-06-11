# Research: sources/binutils-gdb/gdb/testsuite/gdb.reverse/waitpid-reverse.c

Source group: `group-000391-13db60c62c44`
Grouped report: `Docs/researches/groups/group-000391-13db60c62c44_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.reverse/waitpid-reverse.c`
Fork/wait syscall target that sets `status` via `waitpid(-1, &status, 0)` after a child exits `_exit(123)`. Markers isolate the recorded window, and the visible output state is the `status` global.
