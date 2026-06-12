# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lasx/lasx-xvffinth.c

## Purpose
This file checks the LASX intrinsics that convert selected halves of 32-bit integer lanes into double-precision lanes: `__lasx_xvffinth_d_w` for the high half and `__lasx_xvffintl_d_w` for the low half. It is effectively a signed integer widening-plus-lane-selection test.

## Important APIs/data structures
- `__lasx_xvffinth_d_w(__m256i)`: converts the high 32-bit word positions to double-precision.
- `__lasx_xvffintl_d_w(__m256i)`: converts the low 32-bit word positions to double-precision.
- `__m256i` and `__m256d`: input integer storage and widened floating output.
- `ASSERTEQ_64`: compares exact 64-bit output lane encodings.

## Control flow
`main` contains two contiguous phases. The first and larger phase repeatedly calls `xvffinth_d_w` with mixed signed payloads, zeros, all-ones values, small positives, and high-bit patterns that distinguish sign extension from unsigned interpretation. The second phase repeats the same style for `xvffintl_d_w`, focusing on whether the low word positions are selected and widened correctly. Each case is independent and uses explicit raw-bit initialization followed by a single assertion.

## Dependencies
- `../simd_correctness_check.h`
- `<lasxintrin.h>`
- DejaGnu options requesting LASX and disabling strict-aliasing assumptions

## Integration points
This file integrates with the LASX backend in a narrower way than the more general conversion tests: it checks not only numeric conversion but also whether the intrinsic extracts the intended half of the word lanes. It therefore complements both the generic signed conversion tests and the high/low floating conversion tests.

## Risks
- A failing case could indicate either a half-selection bug or a signed-conversion bug; the two concerns are tested together.
- The cases use many “raw integer interpreted as float result” patterns that are not self-describing, so maintainers must infer semantic intent from the intrinsic name and expected bit encodings.
- Since outputs are asserted exactly, any backend change in NaN or exceptional-value treatment would require synchronized updates here.

## Test/build signals
- Build signal: compile requires LASX-enabled LoongArch support.
- Runtime signal: every checkpoint uses `ASSERTEQ_64`, so failures localize to a single input pattern and one of the two half-selection intrinsics.
- Behavioral signal: the file deliberately mixes zeros, negatives, repeated constants, and boundary-sized values to stress sign handling and lane extraction together.
