# Research: sources/binutils-gdb/ld/testsuite/ld-x86-64/mixed1b.s

Source group: `group-000507-f31977489f39`
Grouped report: `Docs/researches/groups/group-000507-f31977489f39_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-x86-64/mixed1b.s`
Purpose: defines global object `foo` initialized with pointer to string `"Hello"`. Integration role is companion data producer for `mixed1a.s`; tests mixed relocations between text and data/string sections. Risk/study note: object `foo` is an address-bearing integer slot, not the string itself.
