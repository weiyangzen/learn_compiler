# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lsx/lsx-vreplve.c

## Purpose
This file validates vector-element replication with a variable index operand. It ensures that `__lsx_vreplve_*` reads the selected element from an existing vector and broadcasts it across all lanes of the destination at byte, halfword, word, and doubleword granularity.

## Important APIs/data structures
- `__m128i` is used for the source vector, expected result, and actual result.
- `int_op1` carries the runtime-selected element index.
- Tested intrinsics are `__lsx_vreplve_b`, `h`, `w`, and `d`.
- `ASSERTEQ_64` compares results.

## Control flow
`main` is a sequence of independent replication scenarios. Each case initializes a source vector and an index, computes a replication using one `vreplve` intrinsic, and compares against a literal expected broadcast vector. The test mixes zero vectors, all-ones vectors, patterned inputs, and odd index constants to exercise how the runtime index is interpreted and masked.

## Dependencies
- `../simd_correctness_check.h`
- `<lsxintrin.h>`
- `-mlsx -w -fno-strict-aliasing`

## Integration points
This file sits between scalar broadcast coverage (`vreplgr2vr`) and immediate-index replication coverage (`vreplvei`). It is important for front-end lowering because the selected lane comes from a scalar register at runtime rather than an encoded immediate.

## Risks
- Many index values are outside the natural lane count for the width, so the test implicitly depends on LSX index masking/wrapping behavior; if that contract changes, expectations will become brittle.
- Manual expected vectors make it hard to see which source lane was intended without reconstructing the lane map.
- The test checks functional output only, not whether the compiler preserves efficient runtime-index code generation.

## Test/build signals
- Positive signal: repeated coverage of `b`, `h`, `w`, and `d` variable-index replication.
- Positive signal: several cases use nontrivial vectors where the selected source lane can be distinguished clearly.
- Gap: no explicit documentation inside the test for index-masking rules, leaving failures more interpretive.
