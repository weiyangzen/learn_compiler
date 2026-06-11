# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/sme-mop4-i16i64.s

Source group: `group-000215-309a9f2ac01e`
Grouped report: `Docs/researches/groups/group-000215-309a9f2ac01e_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sme-mop4-i16i64.s`
Exercises valid SME `mop4` encodings that accumulate into `za?.d` from 16-bit inputs (`z?.h`), covering signed/unsigned and mixed-sign variants: `smop4{a,s}`, `sumop4{a,s}`, `umop4{a,s}`, `usmop4{a,s}`. It systematically varies ZA bank indices (`za0`, `za7`), scalar vs paired Z operands, and edge register numbers (`z14`, `z30`, `z31`) to stress operand class/range handling. This integrates as a positive assembler parser/encoder test for the i16->i64 widening forms; the main study point is the operand grammar symmetry between single-register and `{zN-zN+1}` tuple forms.
