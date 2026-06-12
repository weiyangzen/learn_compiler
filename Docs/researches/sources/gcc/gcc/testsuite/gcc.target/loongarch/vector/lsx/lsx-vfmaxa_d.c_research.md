# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lsx/lsx-vfmaxa_d.c

## Purpose
This file covers the absolute-value comparison family for double lanes: `__lsx_vfmaxa_d` and `__lsx_vfmina_d`. It verifies that GCC implements absolute-max and absolute-min semantics correctly, including behavior around zeros, sign bits, infinities, and arbitrary bit patterns.

## Important APIs/Data Structures
- `__lsx_vfmaxa_d(__m128d, __m128d)`: selects the operand with larger absolute value per double lane.
- `__lsx_vfmina_d(__m128d, __m128d)`: selects the operand with smaller absolute value per double lane.
- `__m128d`: vector carrier for inputs and results.
- `ASSERTEQ_64(__LINE__, expected, actual)`: 64-bit lane comparison.
- Raw `unsigned long *` writes are used to preserve exact operand payloads.

## Control Flow
- The first group of cases tests `vfmaxa_d`.
- The latter group tests `vfmina_d`.
- Each case initializes two operands and one expected result vector, then performs call-and-assert.
- There are no loops or abstractions; the cases are fully unrolled.

## Dependencies
- `../simd_correctness_check.h`.
- `<lsxintrin.h>`.
- GCC testsuite option processing.

## Integration Points
- Sits in the LoongArch LSX target regression suite.
- Covers backend handling of absolute-comparison vector intrinsics, which can differ from plain max/min lowering.
- The file groups the maxa/mina pair as one backend feature family.

## Risks
- Filename captures only half of the file scope; `vfmina_d` cases live here too.
- Absolute-comparison semantics are harder to read from raw bit patterns than from decimal literals.
- Exact result matching may be sensitive to tie-breaking or special-value policy changes.
- Shared unused locals remain from the generic LSX test template.

## Test/Build Signals
- Built with `-mlsx -w -fno-strict-aliasing`.
- Assertions are immediate and line-tagged.
- Passing confirms both absolute-max and absolute-min double intrinsics behave as encoded in the testsuite.
