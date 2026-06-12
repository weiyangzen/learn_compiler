# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/vneg_s.c

## Purpose
This file is a runtime AArch64 vector regression. It executes intrinsic wrappers or vectorized helpers and uses explicit comparisons plus `abort()` to prove the generated Neon/AArch64 code preserves semantics, not just instruction shape.

## Important APIs/data structures
Named functions or wrappers include force_simd, volatile, abort, lanes, size, vnegd_s64, test_vneg_s8, run_test_s8x8, test_vneg_s16, run_test_s16x4, test_vneg_s32, run_test_s32x2, test_vneg_s64, run_test_s64x1, and 10 more. Important macros include force_simd, INHIB_OPTIMIZATION, TEST0, TEST1, TEST2, TEST3, TEST4, TEST5, ANSW0, ANSW1, ANSW2, ANSW3, ANSW4, ANSW5, and 2 more. Header dependencies visible in the file are <arm_neon.h>, <limits.h>. Instruction mnemonics referenced by directives include neg.

## Control flow
Control flow is driven by a small runtime oracle: helper functions build or transform vectors, `main` or a test wrapper iterates over results, and any semantic mismatch terminates through `abort()`. The visible callable surface is force_simd, volatile, abort, lanes, size, vnegd_s64, test_vneg_s8, run_test_s8x8, test_vneg_s16, run_test_s16x4, and 14 more.

## Dependencies
The file depends on the GCC DejaGnu testsuite contract through `dg-do`, `dg-options`, skip rules, and `dg-final` result checks. It includes <arm_neon.h>, <limits.h>. `arm_neon.h` supplies the Neon vector types and intrinsic declarations being validated. Runtime variants rely on libc `abort()` as the failure signal observed by the harness.

## Integration points
Integration is between the AArch64 ACLE/Neon headers, GCC middle-end simplification or vector lowering, and the AArch64 backend instruction selector. The final assembler scans are the integration checkpoint that confirms those layers agree.

## Risks
The main risk is backend drift: GCC can still compile the file while selecting a slower, illegal, or semantically wrong instruction form for one narrow target case. Runtime coverage matters here because many AArch64 vector regressions still match expected mnemonics while returning the wrong lane values.

## Test/build signals
`dg-do`: run. `dg-options`: "-std=gnu99 -O3 -Wno-div-by-zero --save-temps". `dg-final` checks: 8 directive(s), including { dg-final { scan-assembler-times "neg\\tv\[0-9\]+\.8b, v\[0-9\]+\.8b" 1 } }, { dg-final { scan-assembler-times "neg\\tv\[0-9\]+\.4h, v\[0-9\]+\.4h" 1 } }, { dg-final { scan-assembler-times "neg\\tv\[0-9\]+\.2s, v\[0-9\]+\.2s" 1 } }. Primary signal: the file must compile, run, and avoid `abort()` on the target runtime harness.
