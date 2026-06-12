# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/vzip_4.c

## Purpose
This file is a focused AArch64 Neon regression around `vzip_4.c`. It exercises one intrinsic family or combine pattern so GCC's intrinsic expansion, vector lowering, and final instruction selection can be checked with exact assembler expectations.

## Important APIs/data structures
Named functions or wrappers include vector_size, f. Important macros include vector.

## Control flow
The file keeps control flow minimal: assembler scan directives. That reduction is deliberate so GCC's combine, vector, addressing, or prologue/epilogue logic is the only meaningful variable under test.

## Dependencies
The file depends on the GCC DejaGnu testsuite contract through `dg-do`, `dg-options`, skip rules, and `dg-final` result checks.

## Integration points
Integration is between the AArch64 ACLE/Neon headers, GCC middle-end simplification or vector lowering, and the AArch64 backend instruction selector. The final assembler scans are the integration checkpoint that confirms those layers agree.

## Risks
The main risk is backend drift: GCC can still compile the file while selecting a slower, illegal, or semantically wrong instruction form for one narrow target case. These tests are especially sensitive to lane numbering, endianness, immediate encoding boundaries, and missed combine opportunities.

## Test/build signals
`dg-do`: compile. `dg-options`: "-O2". `dg-final` checks: 1 directive(s), including { dg-final { scan-assembler-times {[ \t]*zip2[ \t]+v[0-9]+\.2d} 1 } }. Primary signal: compile or assemble success plus the exact `scan-assembler` or diagnostic expectations embedded in the file.
