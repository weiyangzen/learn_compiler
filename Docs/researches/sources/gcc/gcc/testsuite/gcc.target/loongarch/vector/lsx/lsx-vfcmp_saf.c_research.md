# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lsx/lsx-vfcmp_saf.c

## Purpose
This source tests the LSX signaling-false compare predicate. Its purpose is to verify that the chosen compare form never reports true, regardless of operand contents, while still compiling and executing through the normal LSX intrinsic path.

## Important APIs/data structures
- `__lsx_vfcmp_saf_s` and `__lsx_vfcmp_saf_d` are the only APIs exercised.
- `__m128`, `__m128d`, and `__m128i` are used for operand setup and expected false masks.
- `ASSERTEQ_64` confirms every output mask is zero.

## Control flow
The file consists of many independent false-expectation cases. It seeds diverse operand bit patterns, calls the `_s` or `_d` signaling-false predicate, and immediately checks that the result mask is all zeros. The lack of branching is deliberate: every case is a direct proof that the predicate never becomes true for the sampled inputs.

## Dependencies
- `../simd_correctness_check.h`
- `<lsxintrin.h>`
- `-mlsx -w -fno-strict-aliasing`

## Integration points
This test is part of GCC's LoongArch LSX predicate coverage. It validates that the compiler can expose and lower the signaling-false compare intrinsics without accidentally mapping them to a different compare condition.

## Risks
- Since every expected result is zero, a copy/paste mistake in the called intrinsic could be the main thing this file needs to catch.
- The semantic meaning of "signaling false" is not explained in the file, so maintainers have to infer intent from the intrinsic name and outputs.
- It offers no explicit negative control against another predicate in the same source.

## Test/build signals
- Successful execution shows the compare form always produced zero masks for the tested patterns.
- Any non-zero assertion result is a strong signal that the intrinsic was mapped to the wrong predicate.
- Compilation itself confirms the target headers expose the signaling-false compare entry points.
