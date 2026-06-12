# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/general/nosve_3.c

## Purpose
ACLE intrinsic coverage test that compiles calls around sve, svbool_t, svint8_t and checks that GCC lowers them to the intended SVE semantics.

## Important APIs/Data Structures
- ACLE intrinsics: sve, svbool_t, svint8_t, svptrue_b8, svadd_m.
- Functions under test: __attribute__.
- Key attributes: target("+sve".
- Primary data structures include SVE predicate vectors (`svbool_t`) and sizeless data vectors from `<arm_sve.h>`.

## Control Flow
- Control flow is minimal and mostly linear, because the file exists to isolate a single intrinsic expansion, diagnostic, or optimization case.
- After parsing and optimization, DejaGnu inspects emitted assembly or normalized function bodies to confirm the expected instruction selection and to reject forbidden fallback sequences.

## Dependencies
- Target pragmas request ACLE headers/features through: `arm_sve.h`.
- DejaGnu contract: dg-options "-march=armv8-a".

## Integration Points
- Exercises the ACLE SVE header interface that GCC provides for AArch64 targets.
- Integrates with the GCC testsuite post-processing stage that scans emitted assembly for required and forbidden instruction patterns.
- Validates pragma-based feature enabling, so it sits at the intersection of parsing, target feature gating, and ACLE header exposure.

## Risks
- Assembly-pattern assertions are brittle: harmless instruction scheduling, renaming, or peephole changes can require test updates even when semantics stay correct.
- Many cases depend on predicate granularity and implicit overload resolution, which are common sources of regressions when ACLE builtins or type checking changes.

## Test/Build Signals
- Build flags: `-march=armv8-a`.
- Assembler signals checked: `add z[0-9]+\.b, p[0-7]/m, z[0-9]+\.b, z[0-9]+\.b`.
