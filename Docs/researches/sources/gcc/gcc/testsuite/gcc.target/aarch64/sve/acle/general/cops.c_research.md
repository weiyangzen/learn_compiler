# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/general/cops.c

## Purpose
ACLE intrinsic coverage test that compiles calls around svcntb, svindex_, svbool_t and checks that GCC lowers them to the intended SVE semantics.

## Important APIs/Data Structures
- ACLE intrinsics: svcntb, svindex_, svbool_t, svptrue_b, svcmpeq_, svptest_any, svnot_b_z, svdup_n_, svuint, svindex_u, and related overloads.
- Macros/template machinery: VLEN, DECL_FUNC_UNARY, DECL_FUNC_UNARY_FLOAT, DECL_FUNC_INDEX, DECL_FUNC_INDEX_FLOAT, DECL_FUNC_BINARY, DECL_FUNC_BINARY_SHIFT, DECL_FUNC_BINARY_FLOAT, plus additional helpers.
- Functions under test: __attribute__, __attribute__, __attribute__, __attribute__, __attribute__, __attribute__, __attribute__, __attribute__, plus additional variants.
- Key attributes: noipa.
- Primary data structures include SVE predicate vectors (`svbool_t`) and sizeless data vectors from `<arm_sve.h>`.

## Control Flow
- Control flow is straightforward: setup, call helper routines, compare actual and expected values, then abort or return success.

## Dependencies
- Includes: arm_sve.h, stdio.h.
- DejaGnu contract: dg-options "-O2".
- Runtime execution depends on the `aarch64_sve_hw` target selector providing real SVE hardware in the testsuite.

## Integration Points
- Exercises the ACLE SVE header interface that GCC provides for AArch64 targets.

## Risks
- Many cases depend on predicate granularity and implicit overload resolution, which are common sources of regressions when ACLE builtins or type checking changes.
- Hardware-only execution means failures can be target-environment specific and may not reproduce on non-SVE hosts.

## Test/Build Signals
- Primary mode: `run { target aarch64_sve_hw`.
- Build flags: `-O2`.
- Passing requires execution on an SVE-capable AArch64 target selected by the testsuite.
