# Research: sources/binutils-gdb/gdb/testsuite/gdb.btrace/null-deref.c

Source group: `group-000377-dfe641406970`
Grouped report: `Docs/researches/groups/group-000377-dfe641406970_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.btrace/null-deref.c`
Crash-oriented fixture: `main` sets `int *b = NULL` and dereferences it at `/* BP1. */`. It is useful for tracing up to a faulting instruction and inspecting pre-crash history. Risk is intentional segmentation fault.
