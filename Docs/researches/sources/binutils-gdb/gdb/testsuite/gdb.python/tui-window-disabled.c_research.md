# Research: sources/binutils-gdb/gdb/testsuite/gdb.python/tui-window-disabled.c

Source group: `group-000391-13db60c62c44`
Grouped report: `Docs/researches/groups/group-000391-13db60c62c44_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.python/tui-window-disabled.c`
Simple driver calling `func` ten times with `ATTRIBUTE_NOCLONE` and `noinline` to preserve a visible call/stop stream for TUI event-window tests. Dependency on `attributes.h` is build/configuration relevant; global `volatile int val` gives a stable side effect.
