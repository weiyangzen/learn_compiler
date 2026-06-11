# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/watchpoint-hw.c

Source group: `group-000377-dfe641406970`
Grouped report: `Docs/researches/groups/group-000377-dfe641406970_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/watchpoint-hw.c`
Bare minimum hardware-watchpoint symbol carrier: global `int watchee` plus empty `main`. It exists so the harness can place a hardware watchpoint on a simple data object without runtime noise. No risks beyond toolchain symbol retention.
