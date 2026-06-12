# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/vneg_f.c

## Purpose
This file is a runtime AArch64 vector regression. It executes intrinsic wrappers or vectorized helpers and uses explicit comparisons plus `abort()` to prove the generated Neon/AArch64 code preserves semantics, not just instruction shape.

## Important APIs/data structures
Named functions or wrappers include abort, __builtin_inff, __builtin_inf, volatile, test_vneg_f32, __builtin_isnan, test_vneg_f64, test_vnegq_f32, test_vnegq_f64, main. Important macros include FLT_EPSILON, DBL_EPSILON, FLT_MAX, FLT_MIN, DBL_MAX, DBL_MIN, TEST0, TEST1, TEST2, TEST3_FLT, TEST3_DBL, FLT_INFINITY, DBL_INFINITY, NAN, and 19 more. Header dependencies visible in the file are <arm_neon.h>. Instruction mnemonics referenced by directives include fneg.

## Control flow
Control flow is driven by a small runtime oracle: helper functions build or transform vectors, `main` or a test wrapper iterates over results, and any semantic mismatch terminates through `abort()`. The visible callable surface is abort, __builtin_inff, __builtin_inf, volatile, test_vneg_f32, __builtin_isnan, test_vneg_f64, test_vnegq_f32, test_vnegq_f64, main.

## Dependencies
The file depends on the GCC DejaGnu testsuite contract through `dg-do`, `dg-options`, skip rules, and `dg-final` result checks. It includes <arm_neon.h>. `arm_neon.h` supplies the Neon vector types and intrinsic declarations being validated. Runtime variants rely on libc `abort()` as the failure signal observed by the harness.

## Integration points
Integration is between the AArch64 ACLE/Neon headers, GCC middle-end simplification or vector lowering, and the AArch64 backend instruction selector. The final assembler scans are the integration checkpoint that confirms those layers agree.

## Risks
The main risk is backend drift: GCC can still compile the file while selecting a slower, illegal, or semantically wrong instruction form for one narrow target case. Runtime coverage matters here because many AArch64 vector regressions still match expected mnemonics while returning the wrong lane values.

## Test/build signals
`dg-do`: run. `dg-options`: "--save-temps". `dg-final` checks: 4 directive(s), including { dg-final { scan-assembler-times "fneg\\tv\[0-9\]+\.2s, v\[0-9\]+\.2s" 4 } }, { dg-final { scan-assembler-times "fneg\\td\[0-9\]+, d\[0-9\]+" 8 } }, { dg-final { scan-assembler-times "fneg\\tv\[0-9\]+\.4s, v\[0-9\]+\.4s" 2 } }. Primary signal: the file must compile, run, and avoid `abort()` on the target runtime harness.
