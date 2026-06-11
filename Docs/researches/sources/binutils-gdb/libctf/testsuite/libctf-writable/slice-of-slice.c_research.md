# Research: sources/binutils-gdb/libctf/testsuite/libctf-writable/slice-of-slice.c

Source group: `group-000515-e2b752d769d0`
Grouped report: `Docs/researches/groups/group-000515-e2b752d769d0_research.md`

## `sources/binutils-gdb/libctf/testsuite/libctf-writable/slice-of-slice.c`
- Creates an enum, then a slice of that enum, then a slice of the slice, and verifies `ctf_enum_value()` works through both levels.
- Also adds a variable of slice type. Study note: this is a direct regression for `ctf_type_resolve_unsliced()` and slice encoding/reference traversal.
