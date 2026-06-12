# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lasx/lasx-xvbsll_v.c

## Purpose
This file validates `__lasx_xvbsll_v`, the LASX byte-shift-left-across-vector operation. It checks that shifting by an immediate byte count moves bytes across the 256-bit register in the expected direction and zero-fills vacated positions.

## Important APIs/data structures
- `__lasx_xvbsll_v`: the single intrinsic under test.
- `__m256i`: vector storage for input, expected output, and actual output.
- `ASSERTEQ_64(__LINE__, expected, actual)` from the shared correctness harness.
- Immediate shift counts such as `0x4`, `0x7`, `0xc`, `0x17`, and `0x1d`, which define byte-shift distance.

## Control flow
`main` contains 10 sequential cases. Each case seeds one source vector, records the expected byte-shifted vector, invokes `__lasx_xvbsll_v` with a constant byte count, and validates the result. The selected cases cover zero vectors, small shifts, larger shifts spanning 64-bit lanes, and near-limit shifts where most bytes are shifted out.

## Dependencies
- `../simd_correctness_check.h`
- `<lasxintrin.h>`
- GCC LoongArch LASX target-test build environment

## Integration points
The file integrates with the LASX testsuite as focused coverage for byte-level vector shifting. It verifies intrinsic recognition and backend semantics for whole-vector byte movement, which is distinct from per-element bit operations in the surrounding files.

## Risks
- Only immediate byte counts chosen by the author are tested.
- Since expected vectors are handwritten, off-by-one misunderstandings in byte ordering are a maintenance hazard.
- The test is compact, so it may miss rare edge cases such as implementation differences at maximal shift distances.

## Test/build signals
- Build signal: compilation requires LASX intrinsic support with `-mlasx`.
- Pass signal: 10 `ASSERTEQ_64` comparisons must succeed.
- Semantic signal: unlike most files in this subset, coverage is about byte-lane transport across the full vector rather than toggling a single bit per element.
