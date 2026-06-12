# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lsx/lsx-vavg-2.c

## Purpose
This file covers the unsigned average family for LSX vectors. It checks byte, halfword, word, and doubleword unsigned averaging behavior, complementing the signed coverage in `lsx-vavg-1.c`.

## Important APIs and Data Structures
- `__lsx_vavg_bu`
- `__lsx_vavg_hu`
- `__lsx_vavg_wu`
- `__lsx_vavg_du`
- `__m128i` is the vector storage format for every test case.
- `ASSERTEQ_64` validates computed values.

## Control Flow
`main` walks through a generated set of constant-driven cases. Each case initializes operands, calculates an unsigned average at one width, and compares against a literal expected vector. The patterns intentionally distinguish unsigned from signed behavior by using `0xffff...`, high-bit-set values, and mixed large/small operands where midpoint results differ from signed averaging.

## Dependencies
- `../simd_correctness_check.h`
- `<lsxintrin.h>`
- `-mlsx -w -fno-strict-aliasing`

## Integration Points
This file participates in the GCC LoongArch LSX regression suite and validates intrinsic lowering for unsigned averaging across the full lane-width ladder.

## Risks
- Without knowing LSX naming conventions, the `u` suffix is the main clue that zero-extension and unsigned midpoint rules are expected.
- The test is comprehensive across widths but still sample-based.
- Raw constant initialization makes semantic intent less obvious than a reference implementation would.

## Test/Build Signals
- Must compile in an LSX-capable toolchain configuration.
- Runtime execution is required to prove correctness.
- Edge-heavy constants such as all-ones and high-bit-set operands provide good signals for signedness and rounding regressions.
