# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lsx/lsx-vslt-2.c

## Purpose
This file validates the unsigned LSX strict less-than family. It checks `__lsx_vslt_bu`, `__lsx_vslt_hu`, `__lsx_vslt_wu`, and `__lsx_vslt_du` to ensure comparisons interpret lane values as unsigned.

## Important APIs/data structures
- `__m128i`: vector type used throughout.
- `__lsx_vslt_bu`, `__lsx_vslt_hu`, `__lsx_vslt_wu`, `__lsx_vslt_du`: unsigned less-than intrinsics.
- `ASSERTEQ_64(__LINE__, expected, actual)`: comparison macro from the shared runtime harness.
- The expected-result vectors encode unsigned compare masks, which is the core observable output.

## Control flow
`main` is linear with 24 assertion blocks. Each one:
1. Initializes operand vectors and the expected mask.
2. Calls an unsigned `vslt_*u` intrinsic.
3. Verifies the output.

The file is effectively the unsigned analogue of `lsx-vslt-1.c`, with focus on values whose ordering changes when the high bit is interpreted unsigned.

## Dependencies
- `../simd_correctness_check.h`.
- `<lsxintrin.h>`.
- GCC testsuite directive `-mlsx -w -fno-strict-aliasing`.

## Integration points
- Complements the signed strict-less-than tests and helps isolate unsigned compare lowering bugs.
- Participates in the same LoongArch LSX intrinsic regression harness as the rest of the subset.
- Useful for catching backend mistakes that reuse signed comparison logic for unsigned instructions.

## Risks
- Unsigned semantics depend on carefully selected high-bit patterns; insufficient sampling can leave gaps.
- The smaller case count means this file is narrower than some signed counterparts.
- Dense hand-encoded masks and alias-sensitive initialization remain maintenance hazards.

## Test/build signals
- Runtime test compiled with `-mlsx -w -fno-strict-aliasing`.
- Contains 24 `ASSERTEQ_64` checks.
- Covers unsigned strict less-than forms at byte, halfword, word, and doubleword widths.
- Passing means the backend honored unsigned lane ordering for all sampled inputs and `main` returned `0`.
