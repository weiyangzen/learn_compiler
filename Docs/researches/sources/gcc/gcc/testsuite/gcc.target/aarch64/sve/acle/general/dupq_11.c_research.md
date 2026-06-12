# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/general/dupq_11.c

## Purpose
Vectorizer-focused test that drives a scalar source pattern through GCC and checks tree-dump or assembler evidence for the intended SVE lowering.

## Important APIs/Data Structures
- ACLE intrinsics: svint8_t, svdupq_s8, svint16_t, svdupq_s16, svint32_t, svdupq_s32, svint64_t, svdupq_s64, svdupq.
- Functions under test: f_s8, f_s16, f_s32, f_s64.
- Primary data structures are sizeless SVE vector types from `<arm_sve.h>` together with ordinary scalar arrays or scalars that feed the test.

## Control Flow
- Control flow is minimal and mostly linear, because the file exists to isolate a single intrinsic expansion, diagnostic, or optimization case.
- After parsing and optimization, DejaGnu inspects emitted assembly or normalized function bodies to confirm the expected instruction selection and to reject forbidden fallback sequences.
- The vectorizer dump is also part of the control path: the test only passes if GCC records the expected transformation in the requested dump file.

## Dependencies
- Includes: arm_sve.h, arm_neon.h.
- DejaGnu contract: dg-do compile; dg-options "-O3 -fdump-tree-optimized".

## Integration Points
- Exercises the ACLE SVE header interface that GCC provides for AArch64 targets.
- Integrates with the GCC testsuite post-processing stage that scans emitted assembly for required and forbidden instruction patterns.
- Also integrates with tree-dump validation, tying this file to GCC middle-end vectorizer diagnostics rather than only final assembly.

## Risks
- Assembly-pattern assertions are brittle: harmless instruction scheduling, renaming, or peephole changes can require test updates even when semantics stay correct.

## Test/Build Signals
- Primary mode: `compile`.
- Build flags: `-O3 -fdump-tree-optimized`.
- Assembler signals checked: `dup z[0-9]+\.q, z[0-9]+\.q\[0\]`.
- Tree-dump signals checked: `VEC_PERM_EXPR` in `optimized`.
