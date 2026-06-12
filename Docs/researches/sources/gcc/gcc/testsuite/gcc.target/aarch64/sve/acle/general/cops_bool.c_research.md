# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/general/cops_bool.c

## Purpose
Negative/diagnostic test that checks GCC reports the expected ACLE or pragma diagnostics instead of miscompiling or crashing.

## Important APIs/Data Structures
- ACLE intrinsics: svbool_t, svptrue_b8, svptrue_pat_b8, sveor_b_z, svptest_any, svint8_t, svld1_s8, svindex_s8, svnot_b_z, sv, and related overloads.
- Macros/template machinery: BOOL, BOOL, DECL_FUNC_UNARY, DECL_FUNC_UNARY_COND, VECT_CST, VECT_CSTN, DECL_FUNC_INIT, DECL_FUNC_BINARY, plus additional helpers.
- Functions under test: __attribute__, __attribute__, __attribute__, __attribute__, __attribute__, __attribute__, __attribute__, __attribute__, plus additional variants.
- Key attributes: noipa.
- Primary data structures include SVE predicate vectors (`svbool_t`) and sizeless data vectors from `<arm_sve.h>`.

## Control Flow
- Control flow is straightforward: setup, call helper routines, compare actual and expected values, then abort or return success.
- The semantic “success” path is compilation producing the annotated diagnostics at the marked source locations rather than executing the code.

## Dependencies
- Includes: arm_sve.h.
- DejaGnu contract: dg-options "-O2".
- Runtime execution depends on the `aarch64_sve_hw` target selector providing real SVE hardware in the testsuite.

## Integration Points
- Exercises the ACLE SVE header interface that GCC provides for AArch64 targets.

## Risks
- Diagnostic wording/location checks can fail after frontend refactors that preserve behavior but alter exact messages or note placement.
- Many cases depend on predicate granularity and implicit overload resolution, which are common sources of regressions when ACLE builtins or type checking changes.
- Hardware-only execution means failures can be target-environment specific and may not reproduce on non-SVE hosts.

## Test/Build Signals
- Primary mode: `run { target aarch64_sve_hw`.
- Build flags: `-O2`.
- Passing requires execution on an SVE-capable AArch64 target selected by the testsuite.
