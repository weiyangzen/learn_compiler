# Research: sources/binutils-gdb/libctf/testsuite/libctf-writable/error-propagation.c

Source group: `group-000515-e2b752d769d0`
Grouped report: `Docs/researches/groups/group-000515-e2b752d769d0_research.md`

## `sources/binutils-gdb/libctf/testsuite/libctf-writable/error-propagation.c`
- Parent/child writable-dict regression test for APIs that recurse into parents: it intentionally invalidates imports or uses parent-owned IDs and verifies the error lands on the child dict, not only the parent.
- Key covered APIs include `ctf_func_type_info()`, `ctf_func_type_args()`, `ctf_enum_value()`, `ctf_type_encoding()`, `ctf_add_slice()`, `ctf_lookup_variable()`, and `ctf_type_aname()`. Study note: this maps directly onto many `ofp`/`fp` error-propagation patterns in `ctf-types.c`.
