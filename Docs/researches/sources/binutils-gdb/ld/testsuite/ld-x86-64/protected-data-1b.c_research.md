# Research: sources/binutils-gdb/ld/testsuite/ld-x86-64/protected-data-1b.c

Source group: `group-000507-f31977489f39`
Grouped report: `Docs/researches/groups/group-000507-f31977489f39_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-x86-64/protected-data-1b.c`
Purpose: runtime test that expects same address/value behavior for `protected_data_1a` but different-address behavior for `protected_data_1b`, printing detailed failure messages. Depends on header/API from file 1a and libc `puts`. Integration role is end-to-end semantic validator for protected data under executable vs shared-library definitions.
