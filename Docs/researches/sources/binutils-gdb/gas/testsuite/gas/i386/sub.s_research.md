# Research: sources/binutils-gdb/gas/testsuite/gas/i386/sub.s

Source group: `group-000239-2cbb83cb6684`
Grouped report: `Docs/researches/groups/group-000239-2cbb83cb6684_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/sub.s`
Simple symbol-difference test `movw $bar-foo,%si` with `bar` in `.data`; role is relocation/expression folding for same-file symbol subtraction into a 16-bit immediate; risk is truncation if the distance exceeds 16 bits.
