# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/general/stack_vars_1.c

## Purpose
ACLE intrinsic coverage test that compiles calls around svint32_t, svbool_t, svptrue_b8 and checks that GCC lowers them to the intended SVE semantics.

## Important APIs/Data Structures
- ACLE intrinsics: svint32_t, svbool_t, svptrue_b8, svptest_any, svcmpne, svindex_s32.
- Functions under test: consume, main.
- Key attributes: noipa.
- Primary data structures include SVE predicate vectors (`svbool_t`) and sizeless data vectors from `<arm_sve.h>`.

## Control Flow
- Control flow is straightforward: setup, call helper routines, compare actual and expected values, then abort or return success.

## Dependencies
- Includes: arm_sve.h.
- DejaGnu contract: dg-additional-options "-O2".
- Runtime execution depends on the `aarch64_sve_hw` target selector providing real SVE hardware in the testsuite.

## Integration Points
- Exercises the ACLE SVE header interface that GCC provides for AArch64 targets.

## Risks
- Many cases depend on predicate granularity and implicit overload resolution, which are common sources of regressions when ACLE builtins or type checking changes.
- Hardware-only execution means failures can be target-environment specific and may not reproduce on non-SVE hosts.

## Test/Build Signals
- Primary mode: `run { target aarch64_sve_hw`.
- Passing requires execution on an SVE-capable AArch64 target selected by the testsuite.
