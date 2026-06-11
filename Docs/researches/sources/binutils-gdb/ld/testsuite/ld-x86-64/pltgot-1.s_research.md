# Research: sources/binutils-gdb/ld/testsuite/ld-x86-64/pltgot-1.s

Source group: `group-000507-f31977489f39`
Grouped report: `Docs/researches/groups/group-000507-f31977489f39_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-x86-64/pltgot-1.s`
Purpose: function `plt` both calls `puts` through GOT and jumps to `puts@PLT`. Integration role is comparing GOT-indirect and PLT-indirect forms for the same symbol in one object. Dependency is libc `puts`.
