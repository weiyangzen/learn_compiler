# Research: sources/gcc/gcc/testsuite/gcc.target/arc/builtin_simd.c

## Purpose
This file exercises ARC builtins directly. It verifies that target intrinsics and builtin helpers are accepted with the right operand constraints and lowered to the expected machine instructions.

## Important APIs/data structures
Named functions or wrappers include name, vector_size. Important macros include STEST1, STEST2, STEST3, STEST4, rlimm, Ic, Ib, u3, u6, u8. File-scope objects that shape the test include Va, Vb, Vc.

## Control flow
The file keeps control flow minimal: almost no source-level branching. That reduction is deliberate so GCC's combine, vector, addressing, or prologue/epilogue logic is the only meaningful variable under test.

## Dependencies
The file depends on the GCC DejaGnu testsuite contract through `dg-do`, `dg-options`, skip rules, and `dg-final` result checks.

## Integration points
Integration is direct: ARC builtin declarations feed target-specific expanders, which then have to select the exact instruction or register constraint sequence the directives expect.

## Risks
The main risk is backend drift: GCC can still compile the file while selecting a slower, illegal, or semantically wrong instruction form for one narrow target case. Builtin tests also guard operand constraint handling and immediate-range validation.

## Test/build signals
`dg-do`: compile. `dg-options`: "-O2 -Werror-implicit-function-declaration -mARC700 -msimd". Skip/target gating is present through 1 directive(s). Primary signal: compile or assemble success plus the exact `scan-assembler` or diagnostic expectations embedded in the file.
