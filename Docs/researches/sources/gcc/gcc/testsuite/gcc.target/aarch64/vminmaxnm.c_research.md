# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/vminmaxnm.c

## Purpose
This file is a focused AArch64 Neon regression around `vminmaxnm.c`. It exercises one intrinsic family or combine pattern so GCC's intrinsic expansion, vector lowering, and final instruction selection can be checked with exact assembler expectations.

## Important APIs/data structures
Named functions or wrappers include test_vmaxnm_f64, vmaxnm_f64, test_vminnm_f64, vminnm_f64, test_vmax_f64, vmax_f64, test_vmin_f64, vmin_f64. Header dependencies visible in the file are "arm_neon.h". Project-local include coupling is sources/gcc/gcc/testsuite/gcc.target/aarch64/arm_neon.h. Instruction mnemonics referenced by directives include d0, fmaxnm, fminnm, fmax, fmin.

## Control flow
The file keeps control flow minimal: assembler scan directives. That reduction is deliberate so GCC's combine, vector, addressing, or prologue/epilogue logic is the only meaningful variable under test.

## Dependencies
The file depends on the GCC DejaGnu testsuite contract through `dg-do`, `dg-options`, skip rules, and `dg-final` result checks. It includes "arm_neon.h". Local file coupling appears via sources/gcc/gcc/testsuite/gcc.target/aarch64/arm_neon.h. `arm_neon.h` supplies the Neon vector types and intrinsic declarations being validated.

## Integration points
Integration is between the AArch64 ACLE/Neon headers, GCC middle-end simplification or vector lowering, and the AArch64 backend instruction selector. The final assembler scans are the integration checkpoint that confirms those layers agree.

## Risks
The main risk is backend drift: GCC can still compile the file while selecting a slower, illegal, or semantically wrong instruction form for one narrow target case. These tests are especially sensitive to lane numbering, endianness, immediate encoding boundaries, and missed combine opportunities.

## Test/build signals
`dg-do`: compile. `dg-options`: "-O2". `dg-final` checks: 4 directive(s), including { dg-final { scan-assembler-times "fmaxnm\td0, d0, d1" 1 } }, { dg-final { scan-assembler-times "fminnm\td0, d0, d1" 1 } }, { dg-final { scan-assembler-times "fmax\td0, d0, d1" 1 } }. Primary signal: compile or assemble success plus the exact `scan-assembler` or diagnostic expectations embedded in the file.
