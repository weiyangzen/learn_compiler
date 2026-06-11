# Research: sources/binutils-gdb/ld/testsuite/ld-x86-64/protected-data-1a.c

Source group: `group-000507-f31977489f39`
Grouped report: `Docs/researches/groups/group-000507-f31977489f39_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-x86-64/protected-data-1a.c`
Purpose: C implementation of protected data variables `protected_data_1a/1b` and helper functions reading/writing/checking them. Integration role is provider library for protected data semantics tests. Risk/study note: both symbols are marked protected, but later tests intentionally define a nonprotected main-side `protected_data_1b` to probe copy-relocation/interposition differences.
