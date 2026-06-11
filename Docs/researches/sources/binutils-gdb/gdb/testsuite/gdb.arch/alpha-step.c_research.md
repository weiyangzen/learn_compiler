# Research: sources/binutils-gdb/gdb/testsuite/gdb.arch/alpha-step.c

Source group: `group-000368-90098d1c79c1`
Grouped report: `Docs/researches/groups/group-000368-90098d1c79c1_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/alpha-step.c`
Purpose: Alpha stepping testcase for floating-point conditional branch instructions. Important symbols: C `main` calling `gt/ge/lt/le/eq/ne` with values that should exercise both taken and not-taken paths, and six inline-assembly function bodies containing `fbgt`, `fbge`, `fblt`, `fble`, `fbeq`, and `fbne` at marked stop points. Dependencies: Alpha assembler/ABI and an older C mode tolerant of undeclared function calls for all but `gt`. Integration role: verifies GDB single-stepping over Alpha FP branch instructions. Risks/study notes: modern C compilers would reject the missing prototypes unless the testsuite forces permissive compilation.
