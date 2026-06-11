# Research: sources/binutils-gdb/gas/testsuite/gas/ia64/opc-a-err.s

Source group: `group-000250-3bb2b6c20e2c`
Grouped report: `Docs/researches/groups/group-000250-3bb2b6c20e2c_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/ia64/opc-a-err.s`
Negative operand-range test for IA-64 arithmetic/logical opcodes: out-of-range immediates for `adds`, `addl`, `sub`, `and/or/xor/andcm`, plus suspicious compare-immediate forms. There are no labels; integration is directly with opcode-specific immediate range checking. Study note: this file pairs naturally with `opc-a.pl`, which generates the positive matrix.
