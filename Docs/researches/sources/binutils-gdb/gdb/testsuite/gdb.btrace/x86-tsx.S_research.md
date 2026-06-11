# Research: sources/binutils-gdb/gdb/testsuite/gdb.btrace/x86-tsx.S

Source group: `group-000377-dfe641406970`
Grouped report: `Docs/researches/groups/group-000377-dfe641406970_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.btrace/x86-tsx.S`
Handwritten x86 TSX fixture: `test` executes `xbegin`, then either `xend` and return 0 or jumps to handler and returns 1. It is the actual transactional-memory instruction source used by `tsx.c`. Risks are CPU feature availability and assembler support for TSX mnemonics.
