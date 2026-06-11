# Research: sources/binutils-gdb/gas/testsuite/gas/elf/bignums.s

Source group: `group-000223-30a8f31132f2`
Grouped report: `Docs/researches/groups/group-000223-30a8f31132f2_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/elf/bignums.s`
Purpose: tests that very large integer literals work both when represented internally as ordinary 64-bit constants and when promoted to bignum storage. It emits them into `.byte` and `.hword`, including absurdly long values. Study note: comments explicitly tie behavior to host word size.
