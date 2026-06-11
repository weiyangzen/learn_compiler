# Research: sources/binutils-gdb/gas/testsuite/gas/i386/stN.s

Source group: `group-000239-2cbb83cb6684`
Grouped report: `Docs/researches/groups/group-000239-2cbb83cb6684_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/stN.s`
Intel-syntax test under `.arch .no87` that still references `st` and `st(7)` in `mov`; label `stN` anchors it; role is tokenization of x87 register names when x87 is disabled and comparison against normal symbol syntax like `x(7)`; risk is treating `st` as an ordinary symbol or accepting FPU regs despite `.no87`.
