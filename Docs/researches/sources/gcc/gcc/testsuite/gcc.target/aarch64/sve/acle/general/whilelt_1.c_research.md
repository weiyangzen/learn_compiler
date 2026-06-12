# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/general/whilelt_1.c

## Purpose
ACLE intrinsic coverage test that compiles calls around svbool_t, svwhilelt_b32_s32, svwhilelt_b16_s64 and checks that GCC lowers them to the intended SVE semantics.

## Important APIs/Data Structures
- ACLE intrinsics: svbool_t, svwhilelt_b32_s32, svwhilelt_b16_s64, svwhilelt_b16_s32, svwhilelt_b8_s64, svcntb, svwhilelt_b64_s64.
- Functions under test: test1, test2, test3, test4, test5.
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

## Test/Build Signals
- Primary mode: `compile`.
- Build flags: `-O2`.
- Assembler signals checked: `whilele`; `whilelt`; `ptrue p[0-9]+\.[bhsd], vl1`; `ptrue p[0-9]+\.h, vl3`.
