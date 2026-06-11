# Research: sources/binutils-gdb/libctf/testsuite/libctf-lookup/ambiguous-struct-A.c

Source group: `group-000515-e2b752d769d0`
Grouped report: `Docs/researches/groups/group-000515-e2b752d769d0_research.md`

## `sources/binutils-gdb/libctf/testsuite/libctf-lookup/ambiguous-struct-A.c`
- Fixture defining one version of `struct A` plus `a_array`; intended to collide structurally with another TU’s `struct A`.
- Produces a used array-pointer symbol and a used static instance so dedup/lookup logic has concrete emitted references. Study note: the long-vs-int field shape difference matters only via emitted CTF, not runtime behavior.
