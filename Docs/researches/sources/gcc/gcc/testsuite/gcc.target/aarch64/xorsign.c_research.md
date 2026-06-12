# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/xorsign.c

## Purpose
This file is a focused AArch64 Neon regression around `xorsign.c`. It exercises one intrinsic family or combine pattern so GCC's intrinsic expansion, vector lowering, and final instruction selection can be checked with exact assembler expectations.

## Important APIs/data structures
Named functions or wrappers include check_d_pos, __builtin_copysign, check_f_pos, __builtin_copysignf, check_l_pos, __builtin_copysignl, check_d_neg, check_f_neg, check_l_neg, check_d_pos_rev, check_f_pos_rev, check_l_pos_rev, check_d_neg_rev, check_f_neg_rev, and 1 more. Instruction mnemonics referenced by directives include copysign, fmov.

## Control flow
The file keeps control flow minimal: assembler scan directives. That reduction is deliberate so GCC's combine, vector, addressing, or prologue/epilogue logic is the only meaningful variable under test.

## Dependencies
The file depends on the GCC DejaGnu testsuite contract through `dg-do`, `dg-options`, skip rules, and `dg-final` result checks.

## Integration points
Integration is between the AArch64 ACLE/Neon headers, GCC middle-end simplification or vector lowering, and the AArch64 backend instruction selector. The final assembler scans are the integration checkpoint that confirms those layers agree.

## Risks
The main risk is backend drift: GCC can still compile the file while selecting a slower, illegal, or semantically wrong instruction form for one narrow target case. These tests are especially sensitive to lane numbering, endianness, immediate encoding boundaries, and missed combine opportunities.

## Test/build signals
`dg-do`: compile. `dg-options`: "-O3". `dg-final` checks: 6 directive(s), including { dg-final { scan-assembler-times {eor\tv[0-9]+\.16b, v[0-9]+\.16b, v[0-9]+\.16b} 8 } }, { dg-final { scan-assembler-times {and\tv[0-9]+\.16b, v[0-9]+\.16b, v[0-9]+\.16b} 8 } }, { dg-final { scan-assembler-not "copysign" } }. Primary signal: compile or assemble success plus the exact `scan-assembler` or diagnostic expectations embedded in the file.
