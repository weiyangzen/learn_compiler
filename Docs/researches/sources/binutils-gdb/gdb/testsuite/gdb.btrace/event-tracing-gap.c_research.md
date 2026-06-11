# Research: sources/binutils-gdb/gdb/testsuite/gdb.btrace/event-tracing-gap.c

Source group: `group-000377-dfe641406970`
Grouped report: `Docs/researches/groups/group-000377-dfe641406970_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.btrace/event-tracing-gap.c`
Two-function fixture for event-gap handling: `square(int)` computes `num*num` at `bp1`, and `main` calls it then returns at `bp2`. It supplies a tiny call/return trace with a local assignment in between, useful when the harness injects or inspects event gaps. Risk is low.
