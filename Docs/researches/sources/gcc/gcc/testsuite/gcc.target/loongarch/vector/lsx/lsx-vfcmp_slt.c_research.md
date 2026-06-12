# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lsx/lsx-vfcmp_slt.c

## Purpose
This file checks signaling less-than compare semantics for LSX vectors. It verifies both strictly ordered signaling less-than and signaling unordered-or-less-than variants so predicate selection errors are caught at runtime.

## Important APIs/data structures
- `__lsx_vfcmp_slt_s` and `__lsx_vfcmp_slt_d` are the base signaling less-than intrinsics.
- `__lsx_vfcmp_sult_s` and `__lsx_vfcmp_sult_d` cover signaling unordered-or-less-than.
- `__m128`, `__m128d`, and `__m128i` are the shared test vectors.
- `ASSERTEQ_64` validates integer mask results.

## Control flow
The source uses the same repeated case structure as the rest of this LSX directory. Each case fully initializes operands and the expected result, executes one intrinsic, and asserts immediately. The case list is arranged to mix obvious numeric relationships with special encodings so both ordinary less-than and unordered-inclusive semantics are exercised.

## Dependencies
- `../simd_correctness_check.h`
- `<lsxintrin.h>`
- LSX compile flag set `-mlsx -w -fno-strict-aliasing`

## Integration points
This is one member of the predicate matrix in GCC's LoongArch LSX tests. Together with the other compare files, it helps validate that each intrinsic name reaches the correct target instruction predicate and returns the expected lane mask convention.

## Risks
- The file is maintenance-heavy because all cases are hand-expanded.
- Special-value semantics are encoded implicitly in hex literals.
- There is no software fallback path to distinguish backend bugs from mistaken expectations.

## Test/build signals
- Passing indicates correct signaling less-than behavior for both widths and for the unordered-inclusive companion intrinsics.
- Assertion failures would likely reveal predicate confusion, width-specific lowering bugs, or incorrect lane mask assembly.
- The presence of both ordered and unordered-signaling forms increases regression localization value.
