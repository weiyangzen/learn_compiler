# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/general/cntb_pat_1.c

## Purpose
Compile-time code-generation test that matches function bodies against expected SVE instruction shapes emitted by GCC.

## Important APIs/Data Structures
- ACLE intrinsics: svcntb_pat.
- Functions under test: cntb_pow2, cntb_vl1, cntb_vl2, cntb_vl3, cntb_vl4, cntb_vl5, cntb_vl6, cntb_vl7, plus additional variants.
- Primary data structures are sizeless SVE vector types from `<arm_sve.h>` together with ordinary scalar arrays or scalars that feed the test.

## Control Flow
- Control flow is minimal and mostly linear, because the file exists to isolate a single intrinsic expansion, diagnostic, or optimization case.
- After parsing and optimization, DejaGnu inspects emitted assembly or normalized function bodies to confirm the expected instruction selection and to reject forbidden fallback sequences.

## Dependencies
- Includes: arm_sve.h.
- DejaGnu contract: dg-do compile; dg-additional-options "-O -msve-vector-bits=256".
- The test constrains vector length with `-msve-vector-bits=256` to make code generation deterministic.

## Integration Points
- Exercises the ACLE SVE header interface that GCC provides for AArch64 targets.
- Integrates with the GCC testsuite post-processing stage that scans emitted assembly for required and forbidden instruction patterns.

## Risks
- Assembly-pattern assertions are brittle: harmless instruction scheduling, renaming, or peephole changes can require test updates even when semantics stay correct.

## Test/Build Signals
- Primary mode: `compile`.
- Function-body matching is enabled through `check-function-bodies`, so exact normalized instruction sequences are part of the pass criteria.
