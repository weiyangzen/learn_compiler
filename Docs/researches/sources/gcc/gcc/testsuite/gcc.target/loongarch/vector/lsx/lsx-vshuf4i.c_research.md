# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lsx/lsx-vshuf4i.c

## Purpose
This file is a runtime correctness test for the LSX immediate shuffle family. It validates `__lsx_vshuf4i_b`, `__lsx_vshuf4i_h`, `__lsx_vshuf4i_w`, and `__lsx_vshuf4i_d`, where each call uses a literal immediate control instead of a separate selector vector.

## Important APIs/data structures
- `__m128i`: the only active vector payload type.
- `__lsx_vshuf4i_b`, `__lsx_vshuf4i_h`, `__lsx_vshuf4i_w`, `__lsx_vshuf4i_d`: immediate-controlled shuffle intrinsics.
- Immediate selectors such as `0xc9`, `0x8a`, `0x34`, and other literal control bytes/words are the core API inputs under test.
- `ASSERTEQ_64(__LINE__, expected, actual)` validates each shuffled result.

## Control flow
`main` is a linear series of 44 assertions. Each case:
1. Initializes a source vector.
2. Computes the expected rearrangement manually as a constant.
3. Calls a `vshuf4i_*` intrinsic with a literal immediate.
4. Checks the output.

The test is grouped by lane width and samples many distinct immediate control encodings, which is important because the instruction semantics are driven by immediate bit fields rather than runtime selector vectors.

## Dependencies
- `../simd_correctness_check.h`.
- `<lsxintrin.h>`.
- GCC test flags `-mlsx -w -fno-strict-aliasing`.

## Integration points
- Validates frontend parsing and backend lowering of immediate-form shuffle intrinsics.
- Complements `lsx-vshuf.c`: that file covers variable selectors, while this one isolates the immediate-controlled encoding path.
- Fits directly into the LoongArch LSX runtime regression suite.

## Risks
- Immediate shuffle encodings are easy to misread; both compiler bugs and mistaken expectations can surface as subtle lane-order mismatches.
- The test samples many immediates but still not the full encoding space.
- The generated-template style leaves many unused locals, which adds noise when investigating failures.

## Test/build signals
- Runtime LSX test built with `-mlsx -w -fno-strict-aliasing`.
- Contains 44 `ASSERTEQ_64` checks.
- Covers byte, halfword, word, and doubleword immediate shuffles.
- Success requires every sampled immediate pattern to reconstruct the exact expected vector and exit `0`.
