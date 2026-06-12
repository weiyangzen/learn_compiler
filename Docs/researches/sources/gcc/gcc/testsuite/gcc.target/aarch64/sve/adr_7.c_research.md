# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/adr_7.c

## Purpose
ACLE intrinsic coverage test that compiles calls around svbool_t, svst1, svld1_s32 and checks that GCC lowers them to the intended SVE semantics.

## Important APIs/Data Structures
- ACLE intrinsics: svbool_t, svst1, svld1_s32.
- Functions under test: f.
- Primary data structures include SVE predicate vectors (`svbool_t`) and sizeless data vectors from `<arm_sve.h>`.

## Control Flow
- The dominant control flow is one or more scalar loops written in a vectorizable form; GCC is expected to recognize the pattern and lower it to SVE instructions.
- After parsing and optimization, DejaGnu inspects emitted assembly or normalized function bodies to confirm the expected instruction selection and to reject forbidden fallback sequences.

## Dependencies
- Includes: arm_sve.h.
- DejaGnu contract: dg-do compile; dg-options "-O3".

## Integration Points
- Exercises the ACLE SVE header interface that GCC provides for AArch64 targets.
- Integrates with the GCC testsuite post-processing stage that scans emitted assembly for required and forbidden instruction patterns.

## Risks
- Assembly-pattern assertions are brittle: harmless instruction scheduling, renaming, or peephole changes can require test updates even when semantics stay correct.

## Test/Build Signals
- Primary mode: `compile`.
- Build flags: `-O3`.
- Assembler signals checked: `ld1w z[0-9]+\.s, p[0-9]+/z, \[x[0-9]+\]`; `st1w z[0-9]+\.s, p[0-9]+, \[x[0-9]+\]`; `add x[0-9]+, x[0-9]+, x[0-9]+`; `ld1w z[0-9]+\.s, p[0-9]+/z, \[x[0-9]+, x[0-9]+, lsl 2\]`.
