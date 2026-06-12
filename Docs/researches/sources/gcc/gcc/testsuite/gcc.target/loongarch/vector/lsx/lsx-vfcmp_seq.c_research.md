# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lsx/lsx-vfcmp_seq.c

## Purpose
This test covers floating-point compare-equal semantics in both ordered and unordered-signaling variants. It ensures exact-mask behavior for equality across representative identical, different, and exceptional lane patterns.

## Important APIs/data structures
- `__lsx_vfcmp_seq_s` and `__lsx_vfcmp_seq_d` are the ordered equal comparisons.
- `__lsx_vfcmp_sueq_s` and `__lsx_vfcmp_sueq_d` provide the signaling unordered-or-equal coverage in the same file.
- `__m128`, `__m128d`, and `__m128i` are reused across all cases.
- `ASSERTEQ_64` is the validation macro.

## Control flow
The function is a long series of self-contained equality checks. It populates vector operands with raw bit patterns, writes expected boolean masks, invokes the relevant intrinsic, and asserts immediately. Ordered equal cases appear first, then unordered/equal cases, which lets the file double as a predicate-contrast test.

## Dependencies
- `../simd_correctness_check.h`
- `<lsxintrin.h>`
- GCC test options `-mlsx -w -fno-strict-aliasing`

## Integration points
The source integrates with the LoongArch LSX runtime tests to validate compare predicate lowering. Equality predicates are common enough that this file provides baseline confidence for many higher-level users of the intrinsic headers.

## Risks
- Exact equality on reinterpreted bit patterns can be subtle because values that look numerically close may not compare equal bitwise under floating semantics.
- Mixed coverage of ordered and signaling-unordered predicates increases usefulness but also makes the file denser to audit.
- As with the other compare tests, the oracle is handwritten.

## Test/build signals
- Build success requires LSX intrinsic availability.
- Runtime success shows correct equal-mask generation for both widths and both predicate families.
- Failures would usually indicate predicate encoding mistakes, equality edge-case mishandling, or wrong lane order in the returned mask.
