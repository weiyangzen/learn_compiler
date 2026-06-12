# Research: sources/gcc/gcc/testsuite/gcc.target/arc/builtin_eh.c

## Purpose
This file exercises ARC builtins directly. It verifies that target intrinsics and builtin helpers are accepted with the right operand constraints and lowered to the expected machine instructions.

## Important APIs/data structures
Named functions or wrappers include bar, foo, __builtin_unwind_init, __builtin_eh_return. Instruction mnemonics referenced by directives include r24, r22, r20, r18, r16, r14, r13, r0, fp.

## Control flow
The file keeps control flow minimal: assembler scan directives. That reduction is deliberate so GCC's combine, vector, addressing, or prologue/epilogue logic is the only meaningful variable under test.

## Dependencies
The file depends on the GCC DejaGnu testsuite contract through `dg-do`, `dg-options`, skip rules, and `dg-final` result checks.

## Integration points
Integration is direct: ARC builtin declarations feed target-specific expanders, which then have to select the exact instruction or register constraint sequence the directives expect.

## Risks
The main risk is backend drift: GCC can still compile the file while selecting a slower, illegal, or semantically wrong instruction form for one narrow target case. Builtin tests also guard operand constraint handling and immediate-range validation.

## Test/build signals
`dg-do`: none. `dg-options`: "-O1". `dg-final` checks: 11 directive(s), including { dg-final { scan-assembler "r24" } }, { dg-final { scan-assembler "r22" } }, { dg-final { scan-assembler "r20" } }. Primary signal: compile or assemble success plus the exact `scan-assembler` or diagnostic expectations embedded in the file.
