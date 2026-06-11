# Research: sources/binutils-gdb/gdbsupport/gdb_wait.h

Source group: `group-000414-e328016504ee`
Grouped report: `Docs/researches/groups/group-000414-e328016504ee_research.md`

## `sources/binutils-gdb/gdbsupport/gdb_wait.h`
Portability header defining missing `wait`/`waitpid` status macros and flags, with special MinGW logic delegating `WTERMSIG` to `windows_status_to_termsig`. This is ABI-facing status interpretation glue; study it whenever portable inferior-exit handling matters.
