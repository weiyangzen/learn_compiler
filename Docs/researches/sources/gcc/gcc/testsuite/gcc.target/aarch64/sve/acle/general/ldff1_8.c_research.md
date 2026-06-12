# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/general/ldff1_8.c

## Purpose
ACLE intrinsic coverage test that compiles calls around svint8_t, svbool_t, svptrue_b8 and checks that GCC lowers them to the intended SVE semantics.

## Important APIs/Data Structures
- ACLE intrinsics: svint8_t, svbool_t, svptrue_b8, svsetffr, svldff1, svrdffr, svptest_last, svsel, svdup_s8.
- Functions under test: foo.
- Primary data structures include SVE predicate vectors (`svbool_t`) and sizeless data vectors from `<arm_sve.h>`.

## Control Flow
- Control flow is minimal and mostly linear, because the file exists to isolate a single intrinsic expansion, diagnostic, or optimization case.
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
- Assembler signals checked: `rdffrs`; `(?:b.last|b.nfrst)`; `rdffr`; `ptest`.
