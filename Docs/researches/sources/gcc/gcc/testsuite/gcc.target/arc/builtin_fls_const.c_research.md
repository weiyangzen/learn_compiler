# Research: sources/gcc/gcc/testsuite/gcc.target/arc/builtin_fls_const.c

## Purpose
This file exercises ARC builtins directly. It verifies that target intrinsics and builtin helpers are accepted with the right operand constraints and lowered to the expected machine instructions.

## Important APIs/data structures
Named functions or wrappers include test_fls_cse, __builtin_arc_fls, test_ffs_cse, __builtin_arc_ffs, test_norm_cse, __builtin_arc_norm. Instruction mnemonics referenced by directives include fls, ffs, norm, asl_s.

## Control flow
The file keeps control flow minimal: assembler scan directives. That reduction is deliberate so GCC's combine, vector, addressing, or prologue/epilogue logic is the only meaningful variable under test.

## Dependencies
The file depends on the GCC DejaGnu testsuite contract through `dg-do`, `dg-options`, skip rules, and `dg-final` result checks.

## Integration points
Integration is direct: ARC builtin declarations feed target-specific expanders, which then have to select the exact instruction or register constraint sequence the directives expect.

## Risks
The main risk is backend drift: GCC can still compile the file while selecting a slower, illegal, or semantically wrong instruction form for one narrow target case. Builtin tests also guard operand constraint handling and immediate-range validation.

## Test/build signals
`dg-do`: compile. `dg-options`: "-O2". `dg-final` checks: 4 directive(s), including { dg-final { scan-assembler-times "fls\\s+" 1 } }, { dg-final { scan-assembler-times "ffs\\s+" 1 } }, { dg-final { scan-assembler-times "norm\\s+" 1 } }. Primary signal: compile or assemble success plus the exact `scan-assembler` or diagnostic expectations embedded in the file.
