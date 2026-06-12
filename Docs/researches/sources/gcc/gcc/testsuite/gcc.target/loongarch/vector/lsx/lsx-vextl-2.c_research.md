# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lsx/lsx-vextl-2.c

## Purpose
This file tests the unsigned low-half extension variant `__lsx_vextl_qu_du`. It verifies that the low 64-bit lane is copied into the low half of the result and the upper half is zero-filled rather than sign-filled.

## Important APIs/Data Structures
- `__lsx_vextl_qu_du` is the single intrinsic being exercised.
- `__m128i` stores source and expected result vectors.
- `ASSERTEQ_64` provides runtime checking.

## Control Flow
- `main` runs a short sequence of direct test cases.
- Each case differs mainly in the low 64-bit payload, showing how zeros, all-ones values, and mixed patterns should extend.
- The upper 64-bit source lane is present but semantically ignored by the expected result pattern.

## Dependencies
- Uses `lsxintrin.h` and `../simd_correctness_check.h`.
- Built with `-mlsx -w -fno-strict-aliasing`.

## Integration Points
- Provides the unsigned complement to `lsx-vextl-1.c`.
- Helps distinguish incorrect sign-extension from incorrect lane extraction in LSX backend changes.

## Risks
- Because only the low lane materially affects expectations, reviewers must understand that the visible high-lane source noise is intentional.
- Narrow API coverage means the file is useful for one semantic point but not for broader extension behavior.

## Test/Build Signals
- LSX compilation is mandatory.
- Runtime correctness is determined by `ASSERTEQ_64`.
- No `dg-final` code-shape checks exist in this file.
