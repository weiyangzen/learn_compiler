# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/general/cmplt_2.c

## Purpose
ACLE intrinsic coverage test that compiles calls around svbool_t, svuint8_t, svcmplt and checks that GCC lowers them to the intended SVE semantics.

## Important APIs/Data Structures
- ACLE intrinsics: svbool_t, svuint8_t, svcmplt, svptest_any, svuint16_t, svptrue_b16, svuint32_t, svptrue_b32, svuint64_t, svptrue_b64.
- Functions under test: test1, test2, test3, test4, test5, test6, test7, test8, plus additional variants.
- Primary data structures include SVE predicate vectors (`svbool_t`) and sizeless data vectors from `<arm_sve.h>`.

## Control Flow
- The file is structured as a bank of tiny wrapper functions that call one intrinsic variant per case, often storing the resulting predicate/vector and reducing it with `svptest_*` when needed.
- After parsing and optimization, DejaGnu inspects emitted assembly or normalized function bodies to confirm the expected instruction selection and to reject forbidden fallback sequences.

## Dependencies
- Includes: arm_sve.h.
- DejaGnu contract: dg-do compile; dg-options "-O2".

## Integration Points
- Exercises the ACLE SVE header interface that GCC provides for AArch64 targets.
- Integrates with the GCC testsuite post-processing stage that scans emitted assembly for required and forbidden instruction patterns.

## Risks
- Assembly-pattern assertions are brittle: harmless instruction scheduling, renaming, or peephole changes can require test updates even when semantics stay correct.
- Many cases depend on predicate granularity and implicit overload resolution, which are common sources of regressions when ACLE builtins or type checking changes.

## Test/Build Signals
- Primary mode: `compile`.
- Build flags: `-O2`.
- Assembler signals checked: `cmplo`; `cmplo [^ ]*, #10`; `ptest`.
