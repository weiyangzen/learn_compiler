# Research: sources/binutils-gdb/gas/testsuite/gas/mips/mips16-relax-unextended-1.s

Source group: `group-000260-d22f7752e16f`
Grouped report: `Docs/researches/groups/group-000260-d22f7752e16f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/mips/mips16-relax-unextended-1.s`
Stress test for many `.t` operands under `.set autoextend`, using immediates, symbols, `%hi/%lo`, PC-relative forms, and branches. Integration role is to confirm GAS can auto-extend unencodable operands for MIPS16 relaxation; study note: the comments tag operand-code classes the backend likely uses internally.
