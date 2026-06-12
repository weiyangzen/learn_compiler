# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/vmlsq_laneq.c

## Purpose
This file is a runtime AArch64 vector regression. It executes intrinsic wrappers or vectorized helpers and uses explicit comparisons plus `abort()` to prove the generated Neon/AArch64 code preserves semantics, not just instruction shape.

## Important APIs/data structures
Named functions or wrappers include abort, test1, vcombine_s16, vcreate_s16, vmlsq_laneq_s16, vgetq_lane_u64, vreinterpretq_u64_s16, test2, vcombine_s32, vcreate_s32, vmlsq_laneq_s32, vreinterpretq_u64_s32, test3, vcombine_u16, and 14 more. Header dependencies visible in the file are "arm_neon.h". Project-local include coupling is sources/gcc/gcc/testsuite/gcc.target/aarch64/arm_neon.h.

## Control flow
Control flow is driven by a small runtime oracle: helper functions build or transform vectors, `main` or a test wrapper iterates over results, and any semantic mismatch terminates through `abort()`. The visible callable surface is abort, test1, vcombine_s16, vcreate_s16, vmlsq_laneq_s16, vgetq_lane_u64, vreinterpretq_u64_s16, test2, vcombine_s32, vcreate_s32, and 18 more.

## Dependencies
The file depends on the GCC DejaGnu testsuite contract through `dg-do`, `dg-options`, skip rules, and `dg-final` result checks. It includes "arm_neon.h". Local file coupling appears via sources/gcc/gcc/testsuite/gcc.target/aarch64/arm_neon.h. `arm_neon.h` supplies the Neon vector types and intrinsic declarations being validated. Runtime variants rely on libc `abort()` as the failure signal observed by the harness.

## Integration points
Integration is between the AArch64 ACLE/Neon headers, GCC middle-end simplification or vector lowering, and the AArch64 backend instruction selector. The final assembler scans are the integration checkpoint that confirms those layers agree.

## Risks
The main risk is backend drift: GCC can still compile the file while selecting a slower, illegal, or semantically wrong instruction form for one narrow target case. Runtime coverage matters here because many AArch64 vector regressions still match expected mnemonics while returning the wrong lane values.

## Test/build signals
`dg-do`: run. `dg-options`: "-O3". Primary signal: the file must compile, run, and avoid `abort()` on the target runtime harness.
