# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/vfp-1.c

## Purpose
This file provides a focused AArch64 backend regression. Top comment context: none.

## Important APIs/data structures
Named functions or wrappers include fabsf, sqrtf, fabs, sqrt, test_sf, test_df, test_convert. File-scope objects that shape the test include i1, u1. Instruction mnemonics referenced by directives include fabs, fneg, fadd, fsub, fdiv, fmul, fsqrt, fcmpe, fcvt, fcvtzs, fcvtzu, scvtf, and 1 more.

## Control flow
The file keeps control flow minimal: 2 conditional branch(es), assembler scan directives. That reduction is deliberate so GCC's combine, vector, addressing, or prologue/epilogue logic is the only meaningful variable under test.

## Dependencies
The file depends on the GCC DejaGnu testsuite contract through `dg-do`, `dg-options`, skip rules, and `dg-final` result checks.

## Integration points
Integration is between the reduced test source, DejaGnu directives, and the target backend path implicated by the file name and options.

## Risks
The main risk is backend drift: GCC can still compile the file while selecting a slower, illegal, or semantically wrong instruction form for one narrow target case. These tests are especially sensitive to lane numbering, endianness, immediate encoding boundaries, and missed combine opportunities.

## Test/build signals
`dg-do`: compile. `dg-options`: "-O2". `dg-final` checks: 26 directive(s), including { dg-final { scan-assembler "fabs\ts\[0-9\]*" } }, { dg-final { scan-assembler "fneg\ts\[0-9\]*" } }, { dg-final { scan-assembler "fadd\ts\[0-9\]*" } }. Primary signal: compile or assemble success plus the exact `scan-assembler` or diagnostic expectations embedded in the file.
