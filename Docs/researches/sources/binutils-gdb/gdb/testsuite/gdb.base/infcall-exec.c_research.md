# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/infcall-exec.c

Source group: `group-000373-d1ce6c966143`
Grouped report: `Docs/researches/groups/group-000373-d1ce6c966143_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/infcall-exec.c`
Inferior-call/exec test that rewrites `PATH` from `argv[0]` location, prints it, then `execlp("infcall-exec2", ...)`. Important helper is `set_path`; dependencies are `PATH_MAX`, `putenv`, `execlp`, and `assert`. Risk/study note: it relies on mutable environment via `putenv(path)` where `path` is stack storage, which is normally unsafe, but the immediate `exec` makes that acceptable for the test.
