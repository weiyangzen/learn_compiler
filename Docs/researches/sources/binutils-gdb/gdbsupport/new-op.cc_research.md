# Research: sources/binutils-gdb/gdbsupport/new-op.cc

Source group: `group-000414-e328016504ee`
Grouped report: `Docs/researches/groups/group-000414-e328016504ee_research.md`

## `sources/binutils-gdb/gdbsupport/new-op.cc`
Overrides global `new`/`delete` (except under ASan) to route allocation failure through GDB’s `malloc_failure` path and keep deallocation consistent with `malloc`/`free`. This is runtime-wide behavior with ABI implications; key risks are interaction with sanitizers/tooling, the global nature of replacement operators, and dependence on GDB-specific exception types like `gdb_quit_bad_alloc`.
