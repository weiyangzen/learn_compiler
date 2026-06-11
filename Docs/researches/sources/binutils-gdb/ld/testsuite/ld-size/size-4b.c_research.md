# Research: sources/binutils-gdb/ld/testsuite/ld-size/size-4b.c

Source group: `group-000506-bcb396de227a`
Grouped report: `Docs/researches/groups/group-000506-bcb396de227a_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-size/size-4b.c`
Companion that binds `bar@SIZE` and `foo@SIZE` to both global and static pointers, then returns them through accessor functions. Important symbols are `size_of_bar`, `size_of_foo`, `bar_size_1/2`, `foo_size_1/2`. Integration is verifying relocation correctness regardless of symbol visibility of the pointer holder. Risk/study: function return type is `char *`, but callers interpret it numerically.
