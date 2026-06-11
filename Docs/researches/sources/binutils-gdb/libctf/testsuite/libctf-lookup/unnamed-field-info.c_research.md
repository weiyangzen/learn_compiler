# Research: sources/binutils-gdb/libctf/testsuite/libctf-lookup/unnamed-field-info.c

Source group: `group-000515-e2b752d769d0`
Grouped report: `Docs/researches/groups/group-000515-e2b752d769d0_research.md`

## `sources/binutils-gdb/libctf/testsuite/libctf-lookup/unnamed-field-info.c`
- Compares `ctf_member_info()` bit offsets for many unnamed/nested fields against C `offsetof()` results from the included fixture definition.
- This is a precise regression guard for offset accumulation across unnamed aggregate recursion; any mismatch indicates incorrect offset rebasing.
