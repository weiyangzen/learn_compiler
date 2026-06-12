# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/vector_structure_intrinsics.c

## Purpose
This file provides a focused AArch64 backend regression. Top comment context: none.

## Important APIs/data structures
Named functions or wrappers include ts, TEST_ST1xN, xn, TEST_LD1xN. Important macros include TEST_TBL, TEST_TBX, TEST_STX, TEST_LDX, TEST_STX_LANE, TEST_LDX_LANE, TEST_ST1xN, TEST_LD1xN. Header dependencies visible in the file are <arm_neon.h>. Instruction mnemonics referenced by directives include mov, ldr, str, sp, tbl, tbx, st4, st3, st2, st1, ld4, ld3, and 2 more.

## Control flow
The file keeps control flow minimal: assembler scan directives. That reduction is deliberate so GCC's combine, vector, addressing, or prologue/epilogue logic is the only meaningful variable under test.

## Dependencies
The file depends on the GCC DejaGnu testsuite contract through `dg-do`, `dg-options`, skip rules, and `dg-final` result checks. It includes <arm_neon.h>. `arm_neon.h` supplies the Neon vector types and intrinsic declarations being validated.

## Integration points
Integration is between the reduced test source, DejaGnu directives, and the target backend path implicated by the file name and options.

## Risks
The main risk is backend drift: GCC can still compile the file while selecting a slower, illegal, or semantically wrong instruction form for one narrow target case. These tests are especially sensitive to lane numbering, endianness, immediate encoding boundaries, and missed combine opportunities.

## Test/build signals
`dg-do`: compile. `dg-options`: "-O3 -march=armv8.2-a+bf16". `dg-final` checks: 14 directive(s), including { dg-final { scan-assembler-not "mov\\t" { target aarch64_little_endian } } }, { dg-final { scan-assembler-not "ldr\\t" { target aarch64_little_endian } } }, { dg-final { scan-assembler-not "str\\t" { target aarch64_little_endian } } }. Primary signal: compile or assemble success plus the exact `scan-assembler` or diagnostic expectations embedded in the file.
