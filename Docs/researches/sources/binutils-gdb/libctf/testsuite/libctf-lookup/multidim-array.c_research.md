# Research: sources/binutils-gdb/libctf/testsuite/libctf-lookup/multidim-array.c

Source group: `group-000515-e2b752d769d0`
Grouped report: `Docs/researches/groups/group-000515-e2b752d769d0_research.md`

## `sources/binutils-gdb/libctf/testsuite/libctf-lookup/multidim-array.c`
- Iterates all types in an opened dict and prints names of any arrays, mainly to expose multidimensional-array representation bugs.
- Uses `ctf_type_next()`, `ctf_type_kind()`, and `ctf_type_aname()`. Study note: comment explicitly documents expected compiler-version sensitivity.
