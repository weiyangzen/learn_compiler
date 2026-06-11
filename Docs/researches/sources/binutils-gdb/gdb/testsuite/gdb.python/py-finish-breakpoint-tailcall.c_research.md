# Research: sources/binutils-gdb/gdb/testsuite/gdb.python/py-finish-breakpoint-tailcall.c

Source group: `group-000390-290cd1f3bc85`
Grouped report: `Docs/researches/groups/group-000390-290cd1f3bc85_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-finish-breakpoint-tailcall.c`
Tail-call finish-breakpoint target compiled with optimization assumptions. `tailcall_function` should tail-call `normal_function`, with `noinline`/`noclone` plus comments documenting that the test becomes meaningless if the compiler does not actually emit a tail call.
