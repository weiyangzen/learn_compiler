# Research: sources/binutils-gdb/libctf/testsuite/libctf-regression/type-add-unnamed-struct.c

Source group: `group-000515-e2b752d769d0`
Grouped report: `Docs/researches/groups/group-000515-e2b752d769d0_research.md`

## `sources/binutils-gdb/libctf/testsuite/libctf-regression/type-add-unnamed-struct.c`
- Copies `struct foo` from an opened dict into a fresh writable dict with `ctf_add_type()`, then validates `ctf_member_info()` on members located inside unnamed aggregates.
- This is a regression test for preserving nested unnamed-field topology across cross-dict type cloning.
