# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/vqdml_lane_intrinsics-bad_1.c

## Purpose
This file is a negative AArch64 Neon/ACLE regression test. It is written so GCC reaches intrinsic argument checking and then emits the expected diagnostic, which keeps lane-range, type-matching, or feature-gating rules from regressing silently.

## Important APIs/data structures
Named functions or wrappers include foo, vqdmlal_lane_s16, foo1, vqdmlal_laneq_s16, foo2, vqdmlsl_lane_s16, foo3, vqdmlsl_laneq_s16, foo4, vqdmlal_high_lane_s16, foo5, vqdmlsl_high_lane_s16, foo6, vqdmlal_high_laneq_s16, and 2 more. Header dependencies visible in the file are "arm_neon.h". Project-local include coupling is sources/gcc/gcc/testsuite/gcc.target/aarch64/arm_neon.h.

## Control flow
The file keeps control flow minimal: inline diagnostic expectations. That reduction is deliberate so GCC's combine, vector, addressing, or prologue/epilogue logic is the only meaningful variable under test.

## Dependencies
The file depends on the GCC DejaGnu testsuite contract through `dg-do`, `dg-options`, skip rules, and `dg-final` result checks. It includes "arm_neon.h". Local file coupling appears via sources/gcc/gcc/testsuite/gcc.target/aarch64/arm_neon.h. `arm_neon.h` supplies the Neon vector types and intrinsic declarations being validated.

## Integration points
Integration is between the AArch64 ACLE/Neon headers, GCC middle-end simplification or vector lowering, and the AArch64 backend instruction selector. The final assembler scans are the integration checkpoint that confirms those layers agree.

## Risks
The highest risk is accepting an intrinsic with the wrong lane index, vector width, or argument type, which would turn a required hard error into a silent ABI or codegen bug.

## Test/build signals
`dg-do`: compile. `dg-options`: none. Expected diagnostic coverage: 1 directive(s). Primary signal: compile or assemble success plus the exact `scan-assembler` or diagnostic expectations embedded in the file.
