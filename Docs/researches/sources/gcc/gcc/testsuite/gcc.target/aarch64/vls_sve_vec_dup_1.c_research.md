# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/vls_sve_vec_dup_1.c

## Purpose
This file provides a focused AArch64 backend regression. Top comment context: none.

## Important APIs/data structures
Named functions or wrappers include fasten_main. File-scope objects that shape the test include fasten_main_etot_0.

## Control flow
The file keeps control flow minimal: 2 `for` loop(s), assembler scan directives. That reduction is deliberate so GCC's combine, vector, addressing, or prologue/epilogue logic is the only meaningful variable under test.

## Dependencies
The file depends on the GCC DejaGnu testsuite contract through `dg-do`, `dg-options`, skip rules, and `dg-final` result checks.

## Integration points
Integration is between the reduced test source, DejaGnu directives, and the target backend path implicated by the file name and options.

## Risks
The main risk is backend drift: GCC can still compile the file while selecting a slower, illegal, or semantically wrong instruction form for one narrow target case. These tests are especially sensitive to lane numbering, endianness, immediate encoding boundaries, and missed combine opportunities.

## Test/build signals
`dg-do`: compile. `dg-options`: "-O3 -march=armv8.2-a+sve -msve-vector-bits=128". `dg-final` checks: 1 directive(s), including { dg-final { scan-assembler-not {bfi\tw\[0-9\]+} } }. Primary signal: compile or assemble success plus the exact `scan-assembler` or diagnostic expectations embedded in the file.
