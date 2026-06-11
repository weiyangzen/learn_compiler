# Research: sources/binutils-gdb/gas/testsuite/gas/mips/isa-override-1.s

Source group: `group-000258-ed1e3b075ab1`
Grouped report: `Docs/researches/groups/group-000258-ed1e3b075ab1_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/mips/isa-override-1.s`
Tests nested `.set push/.set pop` with `.set mips3` and `.set mips0`, using instructions/pseudos that require higher ISA support (`ld`, `dli`, `l.d`, `li.d`). It validates temporary ISA overrides and restoration.
