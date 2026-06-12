# Research: sources/gcc/gcc/testsuite/gcc.target/arc/builtin_norm-2.c

## Purpose
This file exercises ARC builtins directly. It verifies that target intrinsics and builtin helpers are accepted with the right operand constraints and lowered to the expected machine instructions.

## Important APIs/data structures
Named functions or wrappers include foo, __builtin_arc_norm. Instruction mnemonics referenced by directives include norm, mov_s.

## Control flow
The file keeps control flow minimal: assembler scan directives. That reduction is deliberate so GCC's combine, vector, addressing, or prologue/epilogue logic is the only meaningful variable under test.

## Dependencies
The file depends on the GCC DejaGnu testsuite contract through `dg-do`, `dg-options`, skip rules, and `dg-final` result checks.

## Integration points
Integration is direct: ARC builtin declarations feed target-specific expanders, which then have to select the exact instruction or register constraint sequence the directives expect.

## Risks
The main risk is backend drift: GCC can still compile the file while selecting a slower, illegal, or semantically wrong instruction form for one narrow target case. Builtin tests also guard operand constraint handling and immediate-range validation.

## Test/build signals
`dg-do`: compile. `dg-options`: "-O2 -mnorm". `dg-final` checks: 2 directive(s), including { dg-final { scan-assembler-not "norm\\s+r0,r0" } }, { dg-final { scan-assembler "mov_s\\s+r0,23" } }. Primary signal: compile or assemble success plus the exact `scan-assembler` or diagnostic expectations embedded in the file.
