# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lsx/lsx-vpackod.c

## Purpose
This file validates the odd-lane packing intrinsics `__lsx_vpackod_*` for LSX. Its role is complementary to `lsx-vpackev.c`: it checks that odd-positioned elements are selected and packed into the destination vector with the correct width-dependent layout.

## Important APIs/data structures
- `__m128i` carries the input and expected output vectors.
- `__lsx_vpackod_b`, `__lsx_vpackod_h`, `__lsx_vpackod_w`, `__lsx_vpackod_d` are the tested intrinsics.
- `ASSERTEQ_64` performs the result validation.
- Operands are materialized by writing two 64-bit halves directly into vector storage.

## Control flow
`main` is a straight-line list of test cases. Each case sets `op0`, `op1`, and `result`, calls one odd-pack intrinsic, then asserts immediately. The cases span zero vectors, repeated patterns, all-ones masks, signed-looking values, and mixed-width data arrangements intended to expose lane-selection mistakes.

## Dependencies
- `../simd_correctness_check.h`
- `<lsxintrin.h>`
- The DejaGNU options comment enabling LSX and disabling strict aliasing assumptions.

## Integration points
The file integrates with the GCC target testsuite for LoongArch. It relies on the common SIMD assertion harness and on the compiler's LSX intrinsic mapping. Together with the even-pack test, it forms a pair that exercises the pack selection rules from both parity directions.

## Risks
- The test is specification-sensitive: if operand order or odd-lane numbering is documented differently than assumed here, the expected vectors would encode that mistake.
- Aliasing-based vector setup is intentionally non-portable and only safe because the test forces `-fno-strict-aliasing`.
- Like nearby tests, it validates runtime values only; it does not prove a particular instruction mnemonic was emitted.

## Test/build signals
- Positive signal: repeated checks across all `vpackod` element widths.
- Build signal: compile must accept LSX intrinsics and target LSX hardware semantics.
- Residual gap: no explicit negative tests for unsupported targets or malformed operands.
