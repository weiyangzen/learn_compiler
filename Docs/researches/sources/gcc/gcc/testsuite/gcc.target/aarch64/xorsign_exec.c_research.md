# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/xorsign_exec.c

## Purpose
This file is a runtime AArch64 vector regression. It executes intrinsic wrappers or vectorized helpers and uses explicit comparisons plus `abort()` to prove the generated Neon/AArch64 code preserves semantics, not just instruction shape.

## Important APIs/data structures
Named functions or wrappers include abort, main, __builtin_copysign, __builtin_copysignf. File-scope objects that shape the test include x, y. Header dependencies visible in the file are <math.h>.

## Control flow
Control flow is driven by a small runtime oracle: helper functions build or transform vectors, `main` or a test wrapper iterates over results, and any semantic mismatch terminates through `abort()`. The visible callable surface is abort, main, __builtin_copysign, __builtin_copysignf.

## Dependencies
The file depends on the GCC DejaGnu testsuite contract through `dg-do`, `dg-options`, skip rules, and `dg-final` result checks. It includes <math.h>. Runtime variants rely on libc `abort()` as the failure signal observed by the harness.

## Integration points
Integration is between the AArch64 ACLE/Neon headers, GCC middle-end simplification or vector lowering, and the AArch64 backend instruction selector. The final assembler scans are the integration checkpoint that confirms those layers agree.

## Risks
The main risk is backend drift: GCC can still compile the file while selecting a slower, illegal, or semantically wrong instruction form for one narrow target case. Runtime coverage matters here because many AArch64 vector regressions still match expected mnemonics while returning the wrong lane values.

## Test/build signals
`dg-do`: run. `dg-options`: "-O -ffast-math". Primary signal: the file must compile, run, and avoid `abort()` on the target runtime harness.
