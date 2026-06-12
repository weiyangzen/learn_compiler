# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lsx/lsx-vfcmp_ceq.c

## Purpose
This file validates equality-style LSX floating compares for both exact-equality and unordered-equality forms. It covers single- and double-precision lanes and checks the packed boolean masks returned by the compare intrinsics.

## Important APIs/Data Structures
- The tested intrinsics are `__lsx_vfcmp_ceq_s`, `__lsx_vfcmp_ceq_d`, `__lsx_vfcmp_cueq_s`, and `__lsx_vfcmp_cueq_d`.
- `__m128` and `__m128d` provide source operands; `__m128i` carries the resulting compare masks.
- `ASSERTEQ_64` is used to compare full-mask vectors, where true lanes usually appear as all ones in the corresponding element width.

## Control Flow
- `main` is structured as a long linear set of compare scenarios.
- It starts with many single-precision `ceq` cases, continues with single-precision `cueq`, then later transitions to double-precision `ceq` and `cueq`.
- The case set mixes zeros, equal finite values, unequal payloads, NaN-like bit patterns, infinities, and partially matching lane arrangements to verify lane-local mask generation.

## Dependencies
- Uses `lsxintrin.h` and `../simd_correctness_check.h`.
- Built under `-mlsx -w -fno-strict-aliasing`.

## Integration Points
- Complements `lsx-vfcmp_caf.c` by covering equality-oriented floating predicates directly through the intrinsic interface.
- Also complements `lsx-vcond-2.c`, which checks compare lowering through vectorized loops rather than direct runtime intrinsic calls.

## Risks
- The file is large and the predicate distinction between `ceq` and `cueq` is subtle, so regressions can be hard to isolate from raw expected masks alone.
- Since results are packed masks, lane-level intent is less obvious than scalarized assertions would be.

## Test/Build Signals
- Requires LSX-enabled compilation and execution.
- Runtime pass/fail is driven by `ASSERTEQ_64`.
- The absence of `scan-assembler` directives means the file enforces semantic compare results rather than exact mnemonic selection.
