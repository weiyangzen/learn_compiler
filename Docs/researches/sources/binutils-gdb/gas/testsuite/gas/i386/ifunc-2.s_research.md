# Research: sources/binutils-gdb/gas/testsuite/gas/i386/ifunc-2.s

Source group: `group-000238-e266f9066d54`
Grouped report: `Docs/researches/groups/group-000238-e266f9066d54_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/ifunc-2.s`
Purpose: relocation stress test for `%gnu_indirect_function` symbols across multiple sections and absolute `.equ` symbols. Important symbols/config: `.text.1`/`.text.2`, `foo1`/`bar1`/`foo2`/`bar2`, `.equ abs1/abs2`, many `.long sym1-sym2`; integration role: validates expression folding and relocation emission involving IFUNC-typed symbols; risks/study notes: the core study point is how type metadata interacts with arithmetic on local, cross-section, and absolute symbols.
