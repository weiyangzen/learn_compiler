# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lsx/lsx-vilvl.c

## Purpose
This file validates the LSX `vilvl` interleave-low family. It ensures the backend correctly interleaves the low halves of two vectors for byte, halfword, word, and doubleword element widths.

## Important APIs/data structures
- `__lsx_vilvl_b`, `__lsx_vilvl_h`, `__lsx_vilvl_w`, `__lsx_vilvl_d`: low-half interleave intrinsics.
- `__lsx_vpickve2gr_b`: incidental extraction helper used once and not central to the test objective.
- `__m128i`: packed integer vector type used for operands and expected outputs.
- `ASSERTEQ_64(__LINE__, expected, actual)`: validates each result.

## Control flow
`main` is a long linear sequence of cases. Each case sets up two source vectors, writes the expected low-half interleave result, calls one `vilvl` intrinsic, and checks the outcome immediately. The selected cases cover zeros, all-ones, mixed signed-looking patterns, and asymmetrical source pairs so that low-half selection and lane interleaving order are both exercised.

## Dependencies
- `../simd_correctness_check.h` for result comparison.
- `<lsxintrin.h>` for the `vilvl` intrinsic API and vector typedefs.
- DejaGNU options `-mlsx -w -fno-strict-aliasing`.

## Integration points
This file is the low-half complement to `lsx-vilvh.c` in the LoongArch LSX permutation tests. Failures here would implicate GCC builtin expansion or backend shuffle lowering for low-lane interleave semantics.

## Risks
- The intent of each expected constant is not narrated, so understanding failures requires familiarity with LSX lane packing.
- A single incidental scalar extraction call adds minor noise when isolating the main interleave behavior.
- Like adjacent tests, it is explicit and sample-based rather than generated from a higher-level reference model.

## Test/build signals
- Runtime success means every `ASSERTEQ_64` check passed.
- Build success means GCC accepted the `vilvl` intrinsic family with LSX enabled.
- Broad width coverage makes it a practical regression signal for low-half lane selection and permutation correctness.
