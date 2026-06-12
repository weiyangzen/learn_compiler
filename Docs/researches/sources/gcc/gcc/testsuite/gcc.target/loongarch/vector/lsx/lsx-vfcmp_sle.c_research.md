# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lsx/lsx-vfcmp_sle.c

## Purpose
This source validates signaling less-or-equal predicates for LSX floating compares. It pairs the base signaling ordered form with the unordered-inclusive version to confirm GCC distinguishes those related predicates correctly.

## Important APIs/data structures
- `__lsx_vfcmp_sle_s` and `__lsx_vfcmp_sle_d` are the signaling less-or-equal forms.
- `__lsx_vfcmp_sule_s` and `__lsx_vfcmp_sule_d` cover signaling unordered-or-less-or-equal.
- `__m128`, `__m128d`, and `__m128i` hold operands and expected masks.
- `ASSERTEQ_64` checks full-mask equality after each call.

## Control flow
The file follows the standard testsuite recipe: write literal lane bits, write the expected mask, call the intrinsic, assert, repeat. It moves through `_sle_*` cases and then `_sule_*` cases, across both single and double precision, without loops or helpers.

## Dependencies
- `../simd_correctness_check.h`
- `<lsxintrin.h>`
- `-mlsx -w -fno-strict-aliasing`

## Integration points
This is a runtime semantic test for the LoongArch backend's compare predicate lowering. It is relevant when changes affect signaling compare encodings or when ordered/unordered distinctions are refactored.

## Risks
- The dense bit-pattern setup obscures which cases are intended to be numeric comparisons versus exceptional encodings.
- Because the same structure is copied many times, accidental intrinsic or expected-mask mismatches are possible.
- The test proves correctness only for the chosen directed cases.

## Test/build signals
- Passing means both signaling less-or-equal predicate families generated the expected true-lane masks.
- A failure likely implicates compare opcode selection or exception-class handling rather than vector register plumbing alone.
- Separate `_s` and `_d` coverage gives width-specific diagnostic value.
