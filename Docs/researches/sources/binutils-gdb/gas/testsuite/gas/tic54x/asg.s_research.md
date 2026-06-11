# Research: sources/binutils-gdb/gas/testsuite/gas/tic54x/asg.s

Source group: `group-000269-a6c9f2100c62`
Grouped report: `Docs/researches/groups/group-000269-a6c9f2100c62_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/tic54x/asg.s`
Purpose: exercises TIC54X substitution symbols via `.asg` and `.eval`, covering operand replacement, label/directive substitution, macro-style text insertion, and loop-time integer updates. Important symbols are `INC`, `FP`, `doit`, `LABEL`, `PSEUDO`, `x`, and `counter`; it depends on assembler features such as `.sslist`, `.loop`, `.endloop`, and expression evaluation. Integration role is a broad substitution/evaluation regression; risks are substitution timing, rebinding `L2` to `0`, and mixed string/token substitution semantics.
