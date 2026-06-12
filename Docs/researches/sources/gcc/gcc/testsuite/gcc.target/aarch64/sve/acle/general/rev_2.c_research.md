# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/general/rev_2.c

## Purpose
ACLE intrinsic coverage test that compiles calls around svbool_t, svrev_b16, svptrue_b16 and checks that GCC lowers them to the intended SVE semantics.

## Important APIs/Data Structures
- ACLE intrinsics: svbool_t, svrev_b16, svptrue_b16, svrev_b32, svptrue_b32, svrev_b64, svptrue_b64.
- Functions under test: test1, test2, test3.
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
- Assembler signals checked: `ptrue p[0-7]\.h`; `ptrue p[0-7]\.s`; `ptrue p[0-7]\.d`; `ptrue p[0-7]\.b`.
