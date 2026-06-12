# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/general/dupq_12.c

## Purpose
ACLE intrinsic coverage test that compiles calls around svint16_t, svdupq_s16 and checks that GCC lowers them to the intended SVE semantics.

## Important APIs/Data Structures
- ACLE intrinsics: svint16_t, svdupq_s16.
- Functions under test: dupq.
- Primary data structures are sizeless SVE vector types from `<arm_sve.h>` together with ordinary scalar arrays or scalars that feed the test.

## Control Flow
- Control flow is minimal and mostly linear, because the file exists to isolate a single intrinsic expansion, diagnostic, or optimization case.
- After parsing and optimization, DejaGnu inspects emitted assembly or normalized function bodies to confirm the expected instruction selection and to reject forbidden fallback sequences.

## Dependencies
- Includes: arm_sve.h.
- DejaGnu contract: dg-do compile; dg-options "-O2"; dg-require-effective-target aarch64_little_endian.

## Integration Points
- Exercises the ACLE SVE header interface that GCC provides for AArch64 targets.
- Integrates with the GCC testsuite post-processing stage that scans emitted assembly for required and forbidden instruction patterns.

## Risks
- Assembly-pattern assertions are brittle: harmless instruction scheduling, renaming, or peephole changes can require test updates even when semantics stay correct.

## Test/Build Signals
- Primary mode: `compile`.
- Build flags: `-O2`.
- Assembler signals checked: `movi v[0-9]+\.4s, #?(?:0xb|11)`.
