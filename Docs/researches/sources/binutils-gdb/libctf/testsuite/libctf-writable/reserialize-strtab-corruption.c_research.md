# Research: sources/binutils-gdb/libctf/testsuite/libctf-writable/reserialize-strtab-corruption.c

Source group: `group-000515-e2b752d769d0`
Grouped report: `Docs/researches/groups/group-000515-e2b752d769d0_research.md`

## `sources/binutils-gdb/libctf/testsuite/libctf-writable/reserialize-strtab-corruption.c`
- Regression test for repeated serialization and rollback not corrupting type names or string contents in a writable dict.
- Uses `ctf_write_mem()`, `ctf_type_name()`, `ctf_snapshot()`, `ctf_add_enumerator()`, and `ctf_rollback()`. This maps directly to `ctf-string.c`’s atom/provisional-strtab/ref-update machinery.
