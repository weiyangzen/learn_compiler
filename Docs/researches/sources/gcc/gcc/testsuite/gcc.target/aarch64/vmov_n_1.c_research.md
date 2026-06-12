# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/vmov_n_1.c

## Purpose
This file is a runtime AArch64 vector regression. It executes intrinsic wrappers or vectorized helpers and uses explicit comparisons plus `abort()` to prove the generated Neon/AArch64 code preserves semantics, not just instruction shape.

## Important APIs/data structures
Named functions or wrappers include abort, volatile, TESTh_8, TESTh_16, TESTh_32, TESTh_64, main, test_vmov_n_f32, test_vmov_n_f64, test_vmov_n_p8, test_vmov_n_p16, test_vmov_n_s8, test_vmov_n_s16, test_vmov_n_s32, and 17 more. Important macros include INHIB_OPTIMIZATION, CONCAT, CONCAT1, REG_INFEX64, REG_INFEX128, REG_INFEX, POSTFIX_N, LANE_POSTFIX, TEST1h, TEST2h, TEST3h, TEST4h, TEST5h, TEST6h, and 64 more. Header dependencies visible in the file are <arm_neon.h>. Instruction mnemonics referenced by directives include dup.

## Control flow
Control flow is driven by a small runtime oracle: helper functions build or transform vectors, `main` or a test wrapper iterates over results, and any semantic mismatch terminates through `abort()`. The visible callable surface is abort, volatile, TESTh_8, TESTh_16, TESTh_32, TESTh_64, main, test_vmov_n_f32, test_vmov_n_f64, test_vmov_n_p8, and 21 more.

## Dependencies
The file depends on the GCC DejaGnu testsuite contract through `dg-do`, `dg-options`, skip rules, and `dg-final` result checks. It includes <arm_neon.h>. `arm_neon.h` supplies the Neon vector types and intrinsic declarations being validated. Runtime variants rely on libc `abort()` as the failure signal observed by the harness.

## Integration points
Integration is between the AArch64 ACLE/Neon headers, GCC middle-end simplification or vector lowering, and the AArch64 backend instruction selector. The final assembler scans are the integration checkpoint that confirms those layers agree.

## Risks
The main risk is backend drift: GCC can still compile the file while selecting a slower, illegal, or semantically wrong instruction form for one narrow target case. Runtime coverage matters here because many AArch64 vector regressions still match expected mnemonics while returning the wrong lane values.

## Test/build signals
`dg-do`: run. `dg-options`: "-O3 --save-temps". `dg-final` checks: 10 directive(s), including { dg-final { scan-assembler-not "dup\\tv\[0-9\]+\.2s, w\[0-9\]+" } }, { dg-final { scan-assembler-times "dup\\tv\[0-9\]+\.2s, v\[0-9\]+\.s\\\[\[0-9\]+\\\]" 3 } }, { dg-final { scan-assembler-times "dup\\tv\[0-9\]+\.8b, w\[0-9\]+" 1 } }. Primary signal: the file must compile, run, and avoid `abort()` on the target runtime harness.
