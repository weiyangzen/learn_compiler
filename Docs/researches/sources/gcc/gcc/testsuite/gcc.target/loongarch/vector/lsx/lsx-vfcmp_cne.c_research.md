# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lsx/lsx-vfcmp_cne.c

## Purpose
This test checks LSX floating-point compare-not-equal predicates. It distinguishes ordinary ordered not-equal from unordered-inclusive not-equal, making sure GCC emits masks correctly when operands are equal, unequal, or have NaN-like encodings.

## Important APIs/data structures
- `__lsx_vfcmp_cne_s` and `__lsx_vfcmp_cne_d` implement ordered compare-not-equal.
- `__lsx_vfcmp_cune_s` and `__lsx_vfcmp_cune_d` implement unordered-or-not-equal.
- `__m128`, `__m128d`, and `__m128i` are the operand/result vector types.
- `ASSERTEQ_64` validates each resulting integer mask vector.

## Control flow
`main` walks through a series of independent cases. Each case writes lane bits into the float or double vectors, sets an expected mask vector, executes the target compare intrinsic, and performs an equality assertion. The source mixes ordered and unordered predicates in the same linear flow so differences in NaN handling show up as distinct expectation changes.

## Dependencies
- `../simd_correctness_check.h`
- `<lsxintrin.h>`
- LSX-enabled compilation via `-mlsx -w -fno-strict-aliasing`

## Integration points
As a GCC testsuite input, this file validates the runtime semantics of LoongArch LSX compare intrinsics. It is especially relevant to backend predicate encoding because not-equal and unordered-not-equal can be easy to conflate during lowering.

## Risks
- Manual expected masks create a risk of oracle errors.
- The test's raw bit stores assume the harness flags remain unchanged.
- The selected samples emphasize semantic corners, but they are still sparse relative to the full operand space.

## Test/build signals
- Successful execution shows exact mask agreement for ordered and unordered not-equal comparisons.
- Failures would likely identify predicate inversion, unordered handling bugs, or lane packing mistakes.
- Since both `_s` and `_d` variants are covered, failures can often be localized to one element width.
