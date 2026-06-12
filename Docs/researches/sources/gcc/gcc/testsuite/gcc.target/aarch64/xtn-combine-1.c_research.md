# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/xtn-combine-1.c

## Purpose
This file is a focused AArch64 Neon regression around `xtn-combine-1.c`. It exercises one intrinsic family or combine pattern so GCC's intrinsic expansion, vector lowering, and final instruction selection can be checked with exact assembler expectations.

## Important APIs/data structures
Named functions or wrappers include d2. Important macros include SIGN, TYPE1, TYPE2. Instruction mnemonics referenced by directives include uzp1, xtn, xtn2.

## Control flow
The file keeps control flow minimal: 1 `for` loop(s), assembler scan directives. That reduction is deliberate so GCC's combine, vector, addressing, or prologue/epilogue logic is the only meaningful variable under test.

## Dependencies
The file depends on the GCC DejaGnu testsuite contract through `dg-do`, `dg-options`, skip rules, and `dg-final` result checks.

## Integration points
Integration is between the AArch64 ACLE/Neon headers, GCC middle-end simplification or vector lowering, and the AArch64 backend instruction selector. The final assembler scans are the integration checkpoint that confirms those layers agree.

## Risks
The main risk is backend drift: GCC can still compile the file while selecting a slower, illegal, or semantically wrong instruction form for one narrow target case. These tests are especially sensitive to lane numbering, endianness, immediate encoding boundaries, and missed combine opportunities.

## Test/build signals
`dg-do`: assemble. `dg-options`: "-O3 --save-temps --param=vect-epilogues-nomask=0". `dg-final` checks: 3 directive(s), including { dg-final { scan-assembler-times {\tuzp1\t} 1 } }, { dg-final { scan-assembler-not {\txtn\t} } }, { dg-final { scan-assembler-not {\txtn2\t} } }. Primary signal: compile or assemble success plus the exact `scan-assembler` or diagnostic expectations embedded in the file.
