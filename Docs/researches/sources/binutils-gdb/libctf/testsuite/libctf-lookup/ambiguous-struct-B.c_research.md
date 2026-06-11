# Research: sources/binutils-gdb/libctf/testsuite/libctf-lookup/ambiguous-struct-B.c

Source group: `group-000515-e2b752d769d0`
Grouped report: `Docs/researches/groups/group-000515-e2b752d769d0_research.md`

## `sources/binutils-gdb/libctf/testsuite/libctf-lookup/ambiguous-struct-B.c`
- Companion fixture with a different `struct A` layout but the same forward/`struct B` pattern.
- Integration role is to create ambiguous same-named types across compilation units for deduplication tests. Risk is intentional ambiguity in type merging.
