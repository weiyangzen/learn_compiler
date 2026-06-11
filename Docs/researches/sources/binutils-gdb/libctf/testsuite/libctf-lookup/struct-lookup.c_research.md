# Research: sources/binutils-gdb/libctf/testsuite/libctf-lookup/struct-lookup.c

Source group: `group-000515-e2b752d769d0`
Grouped report: `Docs/researches/groups/group-000515-e2b752d769d0_research.md`

## `sources/binutils-gdb/libctf/testsuite/libctf-lookup/struct-lookup.c`
- Focused test of `ctf_member_info()` for named direct and nested-unnamed members and of proper failure for a member hidden inside a named union.
- Prints resolved member types via `ctf_type_aname()`. Study note: this targets the recursive name lookup path rather than iterator traversal.
