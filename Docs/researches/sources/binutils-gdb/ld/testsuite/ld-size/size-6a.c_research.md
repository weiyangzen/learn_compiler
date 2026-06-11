# Research: sources/binutils-gdb/ld/testsuite/ld-size/size-6a.c

Source group: `group-000506-bcb396de227a`
Grouped report: `Docs/researches/groups/group-000506-bcb396de227a_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-size/size-6a.c`
Direct-address test for `bar@SIZE` in the main TU. It checks `(long)&size_of_bar == 10` after `set_bar(1,20)` and also validates object access through `bar[]`. Integration covers using the size alias without an intermediate variable. Study note: `&size_of_bar` is the test expression because `size_of_bar` is declared as a pseudo-object symbol.
