# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/retval-large-struct.c

Source group: `group-000376-0a9abed76bce`
Grouped report: `Docs/researches/groups/group-000376-0a9abed76bce_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/retval-large-struct.c`
Purpose: verify returning a large aggregate by value. `struct big_struct_t`, global initializer `big_struct`, and `return_large_struct()` exercise struct-return ABI paths, with `main` assigning into local `test_struct`. Risk/study note: useful for architectures that return large structs indirectly via hidden pointers.
