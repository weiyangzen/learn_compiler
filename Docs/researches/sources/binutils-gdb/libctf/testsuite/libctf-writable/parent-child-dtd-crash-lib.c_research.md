# Research: sources/binutils-gdb/libctf/testsuite/libctf-writable/parent-child-dtd-crash-lib.c

Source group: `group-000515-e2b752d769d0`
Grouped report: `Docs/researches/groups/group-000515-e2b752d769d0_research.md`

## `sources/binutils-gdb/libctf/testsuite/libctf-writable/parent-child-dtd-crash-lib.c`
- Shared regression helper that constructs parent/child dict scenarios and exercises DTD/forward replacement, member/enumerator addition, and array resetting across ownership boundaries.
- Central symbol is `dtd_crash(enum crash_method, int parent_bigger)`, with modes covering `ADD_STRUCT`, `ADD_UNION`, `ADD_MEMBER_OFFSET`, `ADD_MEMBER_ENCODED`, `ADD_ENUM`, `ADD_ENUMERATOR`, and `SET_ARRAY`. Study note: this is explicitly probing parent/child ID-space and forward-promotion bugs.
