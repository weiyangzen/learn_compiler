# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/vfork-follow-parent.c

Source group: `group-000377-dfe641406970`
Grouped report: `Docs/researches/groups/group-000377-dfe641406970_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/vfork-follow-parent.c`
Parent/child control-flow fixture around `vfork()` with two compile-time modes: `TEST_EXEC` builds and `execlp`s `vforked-prog`, while `TEST_EXIT` makes the child `_exit(0)`. `unblock_parent` and `break_parent()` give the harness a way to delay the parent until after child-exit processing, which is the core ordering issue under test. Dependencies are POSIX process APIs and `PATH_MAX`; main risks are mode-dependent behavior and `vfork`’s strict parent/child constraints.
