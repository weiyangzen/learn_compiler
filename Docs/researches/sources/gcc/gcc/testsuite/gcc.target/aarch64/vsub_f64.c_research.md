# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/vsub_f64.c

## Purpose
This file is a runtime AArch64 vector regression. It executes intrinsic wrappers or vectorized helpers and uses explicit comparisons plus `abort()` to prove the generated Neon/AArch64 code preserves semantics, not just instruction shape.

## Important APIs/data structures
Named functions or wrappers include abort, __builtin_isnan, FP_equals, vsub_f64, main, test_vsub_f64_0, test_vsub_f64_1, test_vsub_f64_2, test_vsub_f64_3, test_vsub_f64_4, test_vsub_f64_5. Important macros include TESTA0, TESTA1, TESTA2, TESTA3, TESTA4, TESTA5, TESTB0, TESTB1, TESTB2, TESTB3, TESTB4, TESTB5, ANSW0, ANSW1, and 8 more. Header dependencies visible in the file are <arm_neon.h>. Instruction mnemonics referenced by directives include fsub.

## Control flow
Control flow is driven by a small runtime oracle: helper functions build or transform vectors, `main` or a test wrapper iterates over results, and any semantic mismatch terminates through `abort()`. The visible callable surface is abort, __builtin_isnan, FP_equals, vsub_f64, main, test_vsub_f64_0, test_vsub_f64_1, test_vsub_f64_2, test_vsub_f64_3, test_vsub_f64_4, and 1 more.

## Dependencies
The file depends on the GCC DejaGnu testsuite contract through `dg-do`, `dg-options`, skip rules, and `dg-final` result checks. It includes <arm_neon.h>. `arm_neon.h` supplies the Neon vector types and intrinsic declarations being validated. Runtime variants rely on libc `abort()` as the failure signal observed by the harness.

## Integration points
Integration is between the AArch64 ACLE/Neon headers, GCC middle-end simplification or vector lowering, and the AArch64 backend instruction selector. The final assembler scans are the integration checkpoint that confirms those layers agree.

## Risks
The main risk is backend drift: GCC can still compile the file while selecting a slower, illegal, or semantically wrong instruction form for one narrow target case. Runtime coverage matters here because many AArch64 vector regressions still match expected mnemonics while returning the wrong lane values.

## Test/build signals
`dg-do`: run. `dg-options`: "--save-temps". `dg-final` checks: 1 directive(s), including { dg-final { scan-assembler-times "fsub\\td\[0-9\]+, d\[0-9\]+, d\[0-9\]+" 6 } }. Primary signal: the file must compile, run, and avoid `abort()` on the target runtime harness.
