# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/general/inline_1.c

## Purpose
ACLE intrinsic coverage test that compiles calls around svint32_t, svdup_s32, svadd_x and checks that GCC lowers them to the intended SVE semantics.

## Important APIs/Data Structures
- ACLE intrinsics: svint32_t, svdup_s32, svadd_x, svptrue_b8.
- Functions under test: foo, bar.
- Primary data structures are sizeless SVE vector types from `<arm_sve.h>` together with ordinary scalar arrays or scalars that feed the test.

## Control Flow
- Control flow is minimal and mostly linear, because the file exists to isolate a single intrinsic expansion, diagnostic, or optimization case.

## Dependencies
- Target pragmas request ACLE headers/features through: `arm_sve.h`.
- DejaGnu contract: dg-options "-O2".

## Integration Points
- Exercises the ACLE SVE header interface that GCC provides for AArch64 targets.
- Validates pragma-based feature enabling, so it sits at the intersection of parsing, target feature gating, and ACLE header exposure.

## Risks
- Many cases depend on predicate granularity and implicit overload resolution, which are common sources of regressions when ACLE builtins or type checking changes.

## Test/Build Signals
- Build flags: `-O2`.
