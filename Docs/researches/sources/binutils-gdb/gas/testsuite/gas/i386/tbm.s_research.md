# Research: sources/binutils-gdb/gas/testsuite/gas/i386/tbm.s

Source group: `group-000239-2cbb83cb6684`
Grouped report: `Docs/researches/groups/group-000239-2cbb83cb6684_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/tbm.s`
Very large AMD TBM instruction corpus (`BEXTR`, `BLC*`, `BLS*`, `T1MSKC`, `TZMSK`) over many immediates and addressing modes; `_start` anchors the file; role is exhaustive opcode/addressing validation for the TBM extension; risk is immediate-range/sign handling and operand-template ambiguity.
