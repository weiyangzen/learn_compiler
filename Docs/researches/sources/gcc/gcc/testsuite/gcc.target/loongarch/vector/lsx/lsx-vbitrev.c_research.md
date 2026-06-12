# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lsx/lsx-vbitrev.c

## Purpose
This file tests LSX variable-position bit-reverse/toggle behavior where the bit position comes from a companion vector. It covers byte, halfword, word, and doubleword forms of `vbitrev`.

## Important APIs and Data Structures
- `__lsx_vbitrev_b`
- `__lsx_vbitrev_h`
- `__lsx_vbitrev_w`
- `__lsx_vbitrev_d`
- `__m128i` vectors serve as both source values and selector vectors.
- `ASSERTEQ_64` is used for each check.

## Control Flow
The program is a large sequence of explicit cases. Each case writes a base vector and a selector vector, invokes one `vbitrev_*` intrinsic, and compares against a literal expected result. The coverage includes all-zero sources, all-one selectors, repeated selector patterns such as `0x0040...`, mixed random-looking values, and width-specific behaviors that make it clear the operation is toggling a bit chosen per lane rather than globally across the 128-bit register.

## Dependencies
- `../simd_correctness_check.h`
- `<lsxintrin.h>`
- `-mlsx -w -fno-strict-aliasing`

## Integration Points
This is a backend/runtime regression for GCC's LoongArch LSX support. It is especially useful for catching bugs in selector interpretation and lane-width modular arithmetic.

## Risks
- The selector-to-bit-position mapping is implicit; readers must know LSX semantics or reverse-engineer from examples.
- The long generated file can hide which few APIs actually matter.
- As a runtime test, it says nothing about exact assembly syntax or instruction scheduling quality.

## Test/Build Signals
- Requires LSX-capable compilation and execution.
- Assertion failures should expose incorrect toggling behavior quickly because many cases start from zero and expect single-bit outputs.
- Width diversity increases confidence that byte/halfword/word/doubleword decoding is correct.
