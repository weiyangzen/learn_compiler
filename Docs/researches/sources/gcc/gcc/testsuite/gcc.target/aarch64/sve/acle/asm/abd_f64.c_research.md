# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/asm/abd_f64.c

## Purpose
This file is a GCC AArch64 SVE ACLE assembly test for absolute-difference on 64-bit floating-point lanes. It validates that typed and overloaded intrinsics lower to the intended instruction forms encoded in the comment regexes.

## Important APIs/Data Structures
Primary entry points are `svabd_f64_m, svabd_f64_x, svabd_f64_z, svabd_m, svabd_n_f64_m, svabd_n_f64_x, svabd_n_f64_z, svabd_x` with macro scaffolding from `TEST_UNIFORM_Z, TEST_UNIFORM_ZD`. Key data shapes are `svfloat64_t` plus implicit predicate registers (`p0`, `p1`, `p3`) and vector registers (`z0`, `z1`, `z2`). The file itself does not define these macros or types; it references them through `test_sve_acle.h`.

## Control Flow
The file is organized as a sequence of masked (`_m`), zeroing (`_z`), and merging/extract (`_x`) cases. Each case feeds vector-vector and vector-scalar forms through a `TEST_UNIFORM_*` macro and checks whether register tying, `movprfx` insertion, scalar materialization, and `svptrue` predicates produce the expected absolute-difference instruction sequence.

## Dependencies
The only explicit source-level dependency is `#include "test_sve_acle.h"`, which supplies the `TEST_*` harness macros and ACLE declarations used by this file. The source also depends on SVE predicate-construction intrinsics such as `svptrue_*` where fully-active masks are part of the test matrix. Build orchestration is driven by DejaGnu directives embedded in leading comments: `{ dg-final { check-function-bodies "**" "" "-DCHECK_ASM" } }`.

## Integration Points
The file integrates three layers: ACLE typed intrinsics, the generic overloaded aliases, and GCC’s `check-function-bodies` assembly matcher. Each named case is a small contract asserting that the frontend call shape, predicate mode, and operand ties map onto a specific AArch64 SVE encoding pattern.

## Risks
Incorrect tied/untied register analysis could insert or omit `movprfx`, breaking the regex without changing high-level semantics. The `svptrue_*` cases are looser and mainly guard against regressions that accidentally materialize predicates or extra setup code in fully-active paths.

## Test/Build Signals
The primary pass/fail signal is the `dg-final` `check-function-bodies` scan, which compares each macro-generated function against the regex comment immediately above it. Source-level coverage is broad for this file: 49 named test case(s) and expected instructions such as `fabd, fmov, mov, movprfx, ptrue, ret`.
