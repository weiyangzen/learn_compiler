# Research: sources/binutils-gdb/gdbsupport/gdb-sigmask.h

Source group: `group-000414-e328016504ee`
Grouped report: `Docs/researches/groups/group-000414-e328016504ee_research.md`

## `sources/binutils-gdb/gdbsupport/gdb-sigmask.h`
Macro wrapper selecting `pthread_sigmask` or `sigprocmask` as `gdb_sigmask` when supported. This file is pure portability policy; the only real risk is compile-time feature mismatches, which it explicitly treats as an error.
