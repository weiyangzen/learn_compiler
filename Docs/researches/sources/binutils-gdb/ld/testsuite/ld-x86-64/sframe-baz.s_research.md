# Research: sources/binutils-gdb/ld/testsuite/ld-x86-64/sframe-baz.s

Source group: `group-000507-f31977489f39`
Grouped report: `Docs/researches/groups/group-000507-f31977489f39_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-x86-64/sframe-baz.s`
Purpose: defines `baz` and `qux` with CFI plus `_start` that loads `bar@GOTPCREL` and `foo@GOTPCREL`. Integration role is SFrame generation plus GOT-relocation coexistence test. Risk/study note: `qux` is frameless, offering a second FDE shape.
