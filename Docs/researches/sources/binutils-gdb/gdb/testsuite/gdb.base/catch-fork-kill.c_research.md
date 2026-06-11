# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/catch-fork-kill.c

Source group: `group-000372-3db21322c0dd`
Grouped report: `Docs/researches/groups/group-000372-3db21322c0dd_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/catch-fork-kill.c`
Purpose: exercises fork/vfork catchpoint handling plus descendant cleanup. Key symbols/config: global `fds`, empty `grandparent_done` hook, overrideable `FORK` macro, grandchild infinite `sleep` loop. Dependencies/integration: POSIX `pipe`, `fork`/`vfork`, `read`, `wait`, `alarm`; the `.exp` file can rebuild with `FORK` changed and stop at `grandparent_done`. Risks/study notes: the test intentionally relies on inherited pipe state so failure to kill the grandchild turns into a blocked `read`; most syscalls besides `fork` are unchecked.
