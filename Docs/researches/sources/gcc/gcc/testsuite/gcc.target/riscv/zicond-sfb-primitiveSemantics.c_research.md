# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/zicond-sfb-primitiveSemantics.c

## Purpose
This compile-only RISC-V test focuses on branchless conditional-zero lowering with Zicond and uses
testsuite directives to verify backend behavior instead of program output. The source drives the
backend through helper routines such as primitiveSemantics_00, primitiveSemantics_01,
primitiveSemantics_02, primitiveSemantics_03.

## Important APIs/Data Structures
Defined functions: primitiveSemantics_00, primitiveSemantics_01, primitiveSemantics_02,
primitiveSemantics_03, primitiveSemantics_04, primitiveSemantics_05, primitiveSemantics_06,
primitiveSemantics_07. File-scope state or declarations include b = 0.

## Control Flow
There is no harness-driven runtime path; control flow exists only to shape GCC's optimizer and
instruction selector. The translation unit defines 12 function(s), with prominent entry points
primitiveSemantics_00, primitiveSemantics_01, primitiveSemantics_02, primitiveSemantics_03,
primitiveSemantics_04. Visible branching/loop structure includes 4 `if` occurrence(s). Return
statements appear 12 time(s), which is typical for concise backend probes.

## Dependencies
Build-time gating comes from directives such as { dg-options "-mtune=sifive-7-series
-march=rv64gc_zicond -mabi=lp64d" { target { rv64 } } }; { dg-options "-mtune=sifive-7-series
-march=rv32gc_zicond -mabi=ilp32f" { target { rv32 } } }; { dg-skip-if "" { *-*-* } {"-O0" "-Og"} }.

## Integration Points
The file integrates with GCC's DejaGnu-driven testsuite for the RISC-V backend and relies on target
command-line options embedded in the source.

## Risks
The test is brittle against harmless instruction spelling changes, scheduler differences, or
optimizer rewrites that preserve semantics. Compile-only coverage can miss runtime miscompiles or
ABI breakage if assembly shape still matches the expected regex. Its validity depends on skip logic
staying aligned with optimizer levels and effective-target predicates.

## Test/Build Signals
DejaGnu directives present: { dg-do compile }; { dg-options "-mtune=sifive-7-series
-march=rv64gc_zicond -mabi=lp64d" { target { rv64 } } }; { dg-options "-mtune=sifive-7-series
-march=rv32gc_zicond -mabi=ilp32f" { target { rv32 } } }; { dg-skip-if "" { *-*-* } {"-O0" "-Og"} };
{ dg-final { scan-assembler-times {\mczero\.eqz\M} 6 } }; { dg-final { scan-assembler-times
{\mczero\.nez\M} 6 } }; { dg-final { scan-assembler-not {\mbeq\M} } }; { dg-final { scan-assembler-
not {\mbne\M} } }. The file contains negative assembly assertions, so forbidden patterns are as
important as required ones.
