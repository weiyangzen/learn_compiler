# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/vld2-1.c

## Purpose
This file is a focused AArch64 Neon regression around `vld2-1.c`. It exercises one intrinsic family or combine pattern so GCC's intrinsic expansion, vector lowering, and final instruction selection can be checked with exact assembler expectations.

## Important APIs/data structures
Named functions or wrappers include func1, vld2q_f64, vld2q_lane_f64, func2, vld2_f32, vld2_lane_f32, func3. Header dependencies visible in the file are <arm_neon.h>.

## Control flow
The file keeps control flow minimal: almost no source-level branching. That reduction is deliberate so GCC's combine, vector, addressing, or prologue/epilogue logic is the only meaningful variable under test.

## Dependencies
The file depends on the GCC DejaGnu testsuite contract through `dg-do`, `dg-options`, skip rules, and `dg-final` result checks. It includes <arm_neon.h>. `arm_neon.h` supplies the Neon vector types and intrinsic declarations being validated.

## Integration points
Integration is between the AArch64 ACLE/Neon headers, GCC middle-end simplification or vector lowering, and the AArch64 backend instruction selector. The final assembler scans are the integration checkpoint that confirms those layers agree.

## Risks
The main risk is backend drift: GCC can still compile the file while selecting a slower, illegal, or semantically wrong instruction form for one narrow target case. These tests are especially sensitive to lane numbering, endianness, immediate encoding boundaries, and missed combine opportunities.

## Test/build signals
`dg-do`: compile. `dg-options`: "-O2 -fdump-tree-forwprop1-details". `dg-final` checks: 2 directive(s), including { dg-final { check-function-bodies "**" "" "" } }, { dg-final { scan-tree-dump-times "after previous" 6 "forwprop1" } }. Primary signal: compile or assemble success plus the exact `scan-assembler` or diagnostic expectations embedded in the file.
