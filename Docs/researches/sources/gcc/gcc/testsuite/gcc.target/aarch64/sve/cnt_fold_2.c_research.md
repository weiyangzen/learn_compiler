# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/cnt_fold_2.c

## Purpose
ACLE intrinsic coverage test that compiles calls around svcntw, svcnth, svcntb and checks that GCC lowers them to the intended SVE semantics.

## Important APIs/Data Structures
- ACLE intrinsics: svcntw, svcnth, svcntb.
- Functions under test: f1, f2, f3, f4, f5, f6, f7.
- Primary data structures are sizeless SVE vector types from `<arm_sve.h>` together with ordinary scalar arrays or scalars that feed the test.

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

## Test/Build Signals
- Primary mode: `compile`.
- Build flags: `-O2`.
- Assembler signals checked: `asr`.
