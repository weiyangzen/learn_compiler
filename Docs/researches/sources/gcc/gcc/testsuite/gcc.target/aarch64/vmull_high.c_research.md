# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/vmull_high.c

## Purpose
This file is a focused AArch64 Neon regression around `vmull_high.c`. It exercises one intrinsic family or combine pattern so GCC's intrinsic expansion, vector lowering, and final instruction selection can be checked with exact assembler expectations.

## Important APIs/data structures
Named functions or wrappers include doit, vmull_high_s8, vmull_high_s16, vmull_high_s32, douit, vmull_high_u8, vmull_high_u16, vmull_high_u32. Header dependencies visible in the file are <arm_neon.h>. Instruction mnemonics referenced by directives include smull2, umull2.

## Control flow
The file keeps control flow minimal: assembler scan directives. That reduction is deliberate so GCC's combine, vector, addressing, or prologue/epilogue logic is the only meaningful variable under test.

## Dependencies
The file depends on the GCC DejaGnu testsuite contract through `dg-do`, `dg-options`, skip rules, and `dg-final` result checks. It includes <arm_neon.h>. `arm_neon.h` supplies the Neon vector types and intrinsic declarations being validated.

## Integration points
Integration is between the AArch64 ACLE/Neon headers, GCC middle-end simplification or vector lowering, and the AArch64 backend instruction selector. The final assembler scans are the integration checkpoint that confirms those layers agree.

## Risks
The main risk is backend drift: GCC can still compile the file while selecting a slower, illegal, or semantically wrong instruction form for one narrow target case. These tests are especially sensitive to lane numbering, endianness, immediate encoding boundaries, and missed combine opportunities.

## Test/build signals
`dg-do`: compile. `dg-options`: none. `dg-final` checks: 2 directive(s), including { dg-final { scan-assembler-times "smull2\[ |\t\]*v" 3} }, { dg-final { scan-assembler-times "umull2\[ |\t\]*v" 3} }. Primary signal: compile or assemble success plus the exact `scan-assembler` or diagnostic expectations embedded in the file.
