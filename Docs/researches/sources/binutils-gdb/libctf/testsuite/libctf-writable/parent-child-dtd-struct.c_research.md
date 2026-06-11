# Research: sources/binutils-gdb/libctf/testsuite/libctf-writable/parent-child-dtd-struct.c

Source group: `group-000515-e2b752d769d0`
Grouped report: `Docs/researches/groups/group-000515-e2b752d769d0_research.md`

## `sources/binutils-gdb/libctf/testsuite/libctf-writable/parent-child-dtd-struct.c`
- Thin wrapper invoking `dtd_crash(ADD_STRUCT, ...)`.
- Specifically guards against mistaken promotion of a parent forward into a child-added completed struct.
