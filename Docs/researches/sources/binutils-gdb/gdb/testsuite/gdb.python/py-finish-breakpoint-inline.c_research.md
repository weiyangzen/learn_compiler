# Research: sources/binutils-gdb/gdb/testsuite/gdb.python/py-finish-breakpoint-inline.c

Source group: `group-000390-290cd1f3bc85`
Grouped report: `Docs/researches/groups/group-000390-290cd1f3bc85_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-finish-breakpoint-inline.c`
Inline-frame finish-breakpoint target. `foo` and `bar` are forced inline while `baz` is `noinline`; `global_var` is used as filler to preserve code shape, and comments mark the intended finish site and final breakpoint. Risk: optimizer decisions still matter despite attributes.
