# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/watchpoint-cond-gone-stripped.c

Source group: `group-000377-dfe641406970`
Grouped report: `Docs/researches/groups/group-000377-dfe641406970_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/watchpoint-cond-gone-stripped.c`
Single helper `jumper(void (*)(void))` that indirect-calls its argument. It is meant to be built stripped or paired with another object so that conditional watchpoint state can outlive symbol visibility changes. Study focus is the indirect-call boundary, not the code body.
