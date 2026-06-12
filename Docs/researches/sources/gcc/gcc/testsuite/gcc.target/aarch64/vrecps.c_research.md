# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/vrecps.c

## Purpose
This file is a runtime AArch64 vector regression. It executes intrinsic wrappers or vectorized helpers and uses explicit comparisons plus `abort()` to prove the generated Neon/AArch64 code preserves semantics, not just instruction shape.

## Important APIs/data structures
Named functions or wrappers include test_frecps_float32_t, vrecpes_f32, vrecpss_f32, fabs, test_frecps_float32x2_t, vld1_f32, vrecpe_f32, vrecps_f32, vget_lane_f32, test_frecps_float32x4_t, vld1q_f32, vrecpeq_f32, vrecpsq_f32, vgetq_lane_f32, and 10 more. Header dependencies visible in the file are <arm_neon.h>, <math.h>, <stdlib.h>. Instruction mnemonics referenced by directives include frecpe, frecps.

## Control flow
Control flow is driven by a small runtime oracle: helper functions build or transform vectors, `main` or a test wrapper iterates over results, and any semantic mismatch terminates through `abort()`. The visible callable surface is test_frecps_float32_t, vrecpes_f32, vrecpss_f32, fabs, test_frecps_float32x2_t, vld1_f32, vrecpe_f32, vrecps_f32, vget_lane_f32, test_frecps_float32x4_t, and 14 more.

## Dependencies
The file depends on the GCC DejaGnu testsuite contract through `dg-do`, `dg-options`, skip rules, and `dg-final` result checks. It includes <arm_neon.h>, <math.h>, <stdlib.h>. `arm_neon.h` supplies the Neon vector types and intrinsic declarations being validated. Runtime variants rely on libc `abort()` as the failure signal observed by the harness.

## Integration points
Integration is between the AArch64 ACLE/Neon headers, GCC middle-end simplification or vector lowering, and the AArch64 backend instruction selector. The final assembler scans are the integration checkpoint that confirms those layers agree.

## Risks
The main risk is backend drift: GCC can still compile the file while selecting a slower, illegal, or semantically wrong instruction form for one narrow target case. Runtime coverage matters here because many AArch64 vector regressions still match expected mnemonics while returning the wrong lane values.

## Test/build signals
`dg-do`: run. `dg-options`: "-O3 --save-temps". `dg-final` checks: 10 directive(s), including { dg-final { scan-assembler "frecpe\\ts\[0-9\]+, s\[0-9\]+" } }, { dg-final { scan-assembler "frecps\\ts\[0-9\]+, s\[0-9\]+, s\[0-9\]+" } }, { dg-final { scan-assembler "frecpe\\tv\[0-9\]+.2s, v\[0-9\]+.2s" } }. Primary signal: the file must compile, run, and avoid `abort()` on the target runtime harness.
