# Research: sources/binutils-gdb/gdb/testsuite/gdb.opt/clobbered-registers-O2.c

Source group: `group-000389-c08a516954ed`
Grouped report: `Docs/researches/groups/group-000389-c08a516954ed_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.opt/clobbered-registers-O2.c`
Driver TU for the clobbered-registers test. Volatile locals `x` and `y` are initialized then passed by address to `gen_movsd`. The volatility reduces over-optimization, while cross-TU calls preserve interesting register traffic. Risk/study: intentionally returns an invalid dereference result path if actually executed normally, but the debugger test likely intercepts earlier.
