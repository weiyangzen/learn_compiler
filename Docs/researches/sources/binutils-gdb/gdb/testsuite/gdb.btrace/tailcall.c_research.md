# Research: sources/binutils-gdb/gdb/testsuite/gdb.btrace/tailcall.c

Source group: `group-000377-dfe641406970`
Grouped report: `Docs/researches/groups/group-000377-dfe641406970_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.btrace/tailcall.c`
Simpler C tail-call source where `foo()` returns `bar()`. Its role is the baseline single-tail-call case for btrace, mirrored by generated assembly. Dependencies are none; risk is again compiler optimization fidelity.
