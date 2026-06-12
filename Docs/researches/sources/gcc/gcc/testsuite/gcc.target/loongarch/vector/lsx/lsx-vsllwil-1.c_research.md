# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lsx/lsx-vsllwil-1.c

## Purpose
This file is a runtime correctness test for signed widen-and-left-shift LSX operations. It checks `__lsx_vsllwil_h_b`, `__lsx_vsllwil_w_h`, and `__lsx_vsllwil_d_w`, which widen narrower signed lanes and then shift them left by an immediate amount.

## Important APIs/data structures
- `__m128i`: vector type used for packed source lanes and widened results.
- `__lsx_vsllwil_h_b`, `__lsx_vsllwil_w_h`, `__lsx_vsllwil_d_w`: signed widen-left-shift intrinsics under test.
- Immediate shift counts are encoded directly in the call sites.
- `ASSERTEQ_64(__LINE__, expected, actual)` checks that widening and shifting produced the exact expected packed result.

## Control flow
`main` is linear with 32 assertions. Each block:
1. Initializes a packed vector of narrow source elements.
2. Encodes the expected widened-and-shifted result.
3. Calls one `vsllwil_*` intrinsic.
4. Asserts equality.

The key semantic feature is that each instruction performs two transformations together: sign-preserving widening plus left shift. The test cases therefore target both sign handling and positional shift behavior.

## Dependencies
- `../simd_correctness_check.h`.
- `<lsxintrin.h>`.
- Test flags `-mlsx -w -fno-strict-aliasing`.

## Integration points
- Exercises a compound LSX instruction family that is more complex than plain shifts because type widening is part of the contract.
- Complements `lsx-vsllwil-2.c`, which covers the unsigned widening variants.
- Integrates directly with GCC’s LoongArch LSX intrinsic runtime suite.

## Risks
- Compound semantics mean a failure could come from sign extension, widening layout, or shift count handling, which makes diagnosis less local.
- Signed widening corner cases depend heavily on chosen source bit patterns.
- The expected values are hand-constructed and therefore easy to get wrong during maintenance.

## Test/build signals
- Runtime test built with `-mlsx -w -fno-strict-aliasing`.
- Contains 32 `ASSERTEQ_64` checks.
- Covers signed byte-to-halfword, halfword-to-word, and word-to-doubleword widen-left-shift intrinsics.
- Passing means both widening and left shifting behaved correctly for the sampled cases.
