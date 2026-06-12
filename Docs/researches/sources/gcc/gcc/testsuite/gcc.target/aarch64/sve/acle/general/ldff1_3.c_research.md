# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/general/ldff1_3.c

## Purpose
ACLE intrinsic coverage test that compiles calls around svint8_t, svsetffr, svbool_t and checks that GCC lowers them to the intended SVE semantics.

## Important APIs/Data Structures
- ACLE intrinsics: svint8_t, svsetffr, svbool_t, svptrue_b8, svldff1, svadd_x, svmul_x.
- Functions under test: foo.
- Primary data structures include SVE predicate vectors (`svbool_t`) and sizeless data vectors from `<arm_sve.h>`.

## Control Flow
- Control flow is minimal and mostly linear, because the file exists to isolate a single intrinsic expansion, diagnostic, or optimization case.
- After parsing and optimization, DejaGnu inspects emitted assembly or normalized function bodies to confirm the expected instruction selection and to reject forbidden fallback sequences.

## Dependencies
- Includes: arm_sve.h.
- DejaGnu contract: dg-do compile; dg-options "-O2 -fschedule-insns".

## Integration Points
- Exercises the ACLE SVE header interface that GCC provides for AArch64 targets.
- Integrates with the GCC testsuite post-processing stage that scans emitted assembly for required and forbidden instruction patterns.

## Risks
- Assembly-pattern assertions are brittle: harmless instruction scheduling, renaming, or peephole changes can require test updates even when semantics stay correct.
- Many cases depend on predicate granularity and implicit overload resolution, which are common sources of regressions when ACLE builtins or type checking changes.

## Test/Build Signals
- Primary mode: `compile`.
- Build flags: `-O2 -fschedule-insns`.
- Assembler signals checked: `ldff1b z[0-9]+\.b, p[0-7]/z, \[x0\] .* ldff1b z[0-9]+\.b, p[0-7]/z, \[x1\]`.
