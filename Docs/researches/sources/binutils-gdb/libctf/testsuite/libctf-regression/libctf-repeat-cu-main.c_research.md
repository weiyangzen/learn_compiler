# Research: sources/binutils-gdb/libctf/testsuite/libctf-regression/libctf-repeat-cu-main.c

Source group: `group-000515-e2b752d769d0`
Grouped report: `Docs/researches/groups/group-000515-e2b752d769d0_research.md`

## `sources/binutils-gdb/libctf/testsuite/libctf-regression/libctf-repeat-cu-main.c`
- Companion fixture declaring functions `a/b/c` and a local `ret_t` typedef that conflicts with possible library variants.
- Used to create a multi-CU binary for repeat-CU or deduplication behavior; runtime behavior is irrelevant beyond referencing the symbols.
