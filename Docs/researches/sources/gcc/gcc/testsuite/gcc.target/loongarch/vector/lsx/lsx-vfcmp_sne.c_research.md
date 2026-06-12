# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lsx/lsx-vfcmp_sne.c

## Purpose
This test validates signaling compare-not-equal operations for LSX. It covers both the direct signaling not-equal predicate and the signaling unordered-or-not-equal predicate so the backend's treatment of exceptional values is observable.

## Important APIs/data structures
- `__lsx_vfcmp_sne_s` and `__lsx_vfcmp_sne_d` are the primary signaling not-equal intrinsics.
- `__lsx_vfcmp_sune_s` and `__lsx_vfcmp_sune_d` extend the file to unordered-or-not-equal checks.
- `__m128`, `__m128d`, and `__m128i` are the key vector data structures.
- `ASSERTEQ_64` is used for every validation step.

## Control flow
The program is purely sequential. Every block sets operand lanes from integer literals, assigns an expected mask, calls the relevant compare intrinsic, and asserts. The same pattern is applied across ordered-signaling and unordered-signaling forms, making the file a compact predicate comparison matrix for not-equal semantics.

## Dependencies
- `../simd_correctness_check.h`
- `<lsxintrin.h>`
- GCC test options `-mlsx -w -fno-strict-aliasing`

## Integration points
Within the GCC LoongArch LSX testsuite, this file validates runtime semantics for a compare family that is easy to mis-handle when NaNs or other unordered cases are involved. It gives direct feedback on backend predicate encoding.

## Risks
- The file's meaning depends heavily on understanding which hex patterns correspond to ordinary values versus unordered cases.
- Repetitive structure can hide a copy/paste error in either expected masks or intrinsic calls.
- The test does not attempt to measure signaling exceptions, only the returned boolean masks.

## Test/build signals
- Successful execution means both signaling not-equal predicate families produced exact expected masks.
- Failures would be strong indicators of wrong unordered handling or compare predicate inversion.
- Width-specific `_s` and `_d` checks help localize backend regressions.
