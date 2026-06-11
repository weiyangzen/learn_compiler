# Research: sources/binutils-gdb/libctf/testsuite/libctf-regression/pptrtab.c

Source group: `group-000515-e2b752d769d0`
Grouped report: `Docs/researches/groups/group-000515-e2b752d769d0_research.md`

## `sources/binutils-gdb/libctf/testsuite/libctf-regression/pptrtab.c`
- Archive-wide regression for pointer-type lookup by name (`a_t *`) when pointee and pointer live in different dicts, and for negative lookup of `b_t *`.
- Uses `ctf_archive_next()`, `ctf_lookup_by_name()`, and `ctf_type_reference()`. Study note: this targets parent-pointer-table lazy population across archive members.
