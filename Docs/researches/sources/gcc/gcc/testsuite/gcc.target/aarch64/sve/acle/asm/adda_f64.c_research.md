# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/asm/adda_f64.c

## Purpose
This file is a GCC AArch64 SVE ACLE assembly test for fold-left accumulation on 64-bit floating-point lanes. It validates that typed and overloaded intrinsics lower to the intended instruction forms encoded in the comment regexes.

## Important APIs/Data Structures
Primary entry points are `svadda, svadda_f64` with macro scaffolding from `TEST_FOLD_LEFT_D`. Key data shapes are `svfloat64_t` plus implicit predicate registers (`p0`, `p1`, `p3`) and vector registers (`z0`, `z1`, `z2`). The file itself does not define these macros or types; it references them through `test_sve_acle.h`.

## Control Flow
The control flow is a tiny fold-left reduction harness. One case keeps the incoming scalar accumulator in place and another forces a register move from an alternate scalar source, then both paths must lower to `fadda` followed by a return.

## Dependencies
The only explicit source-level dependency is `#include "test_sve_acle.h"`, which supplies the `TEST_*` harness macros and ACLE declarations used by this file. Build orchestration is driven by DejaGnu directives embedded in leading comments: `{ dg-skip-if "" { *-*-* } { "-DSTREAMING_COMPATIBLE" } { "" } }`; `{ dg-final { check-function-bodies "**" "" "-DCHECK_ASM" } }`.

## Integration Points
This file integrates ACLE frontend typing, GCC overload resolution, and AArch64 backend instruction selection for scalar-producing SVE operations. The expected assembly comments are the contract between the source-level intrinsic call and the backend lowering that the testsuite enforces.

## Risks
Scalar accumulator register shuffling is the main hazard because one case deliberately sources the fold accumulator from a non-return scalar register.

## Test/Build Signals
The primary pass/fail signal is the `dg-final` `check-function-bodies` scan, which compares each macro-generated function against the regex comment immediately above it. A leading `dg-skip-if` gate suppresses the file under `-DSTREAMING_COMPATIBLE`, so skipped coverage there is intentional. Source-level coverage is broad for this file: 2 named test case(s) and expected instructions such as `fadda, fmov, ret`.
