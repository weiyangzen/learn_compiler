# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/general/dupq_3.c

## Purpose
ACLE intrinsic coverage test that compiles calls around svint32_t, svdupq_s32 and checks that GCC lowers them to the intended SVE semantics.

## Important APIs/Data Structures
- ACLE intrinsics: svint32_t, svdupq_s32.
- Functions under test: dupq.
- Primary data structures are sizeless SVE vector types from `<arm_sve.h>` together with ordinary scalar arrays or scalars that feed the test.

## Control Flow
- Control flow is minimal and mostly linear, because the file exists to isolate a single intrinsic expansion, diagnostic, or optimization case.
- After parsing and optimization, DejaGnu inspects emitted assembly or normalized function bodies to confirm the expected instruction selection and to reject forbidden fallback sequences.

## Dependencies
- Target pragmas request ACLE headers/features through: `arm_sve.h`.
- DejaGnu contract: dg-do compile; dg-options "-O2 -mlittle-endian".

## Integration Points
- Exercises the ACLE SVE header interface that GCC provides for AArch64 targets.
- Integrates with the GCC testsuite post-processing stage that scans emitted assembly for required and forbidden instruction patterns.
- Validates pragma-based feature enabling, so it sits at the intersection of parsing, target feature gating, and ACLE header exposure.

## Risks
- Assembly-pattern assertions are brittle: harmless instruction scheduling, renaming, or peephole changes can require test updates even when semantics stay correct.

## Test/Build Signals
- Primary mode: `compile`.
- Build flags: `-O2 -mlittle-endian`.
- Assembler signals checked: `index z[0-9]+\.s, #0, #1`; `ins v[0-9]+\.s\[2\], w0`; `dup z[0-9]+\.q, z[0-9]+\.q\[0\]`.
