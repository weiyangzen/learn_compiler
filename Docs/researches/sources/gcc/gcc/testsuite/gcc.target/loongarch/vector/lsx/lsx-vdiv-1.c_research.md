# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lsx/lsx-vdiv-1.c

## Purpose
This runtime test validates signed integer vector division across LSX byte, halfword, word, and doubleword lanes. It checks how `vdiv` handles zeros, `-1`, equal operands, mixed signs, and nontrivial divisors.

## Important APIs/Data Structures
- `__lsx_vdiv_b`, `__lsx_vdiv_h`, `__lsx_vdiv_w`, `__lsx_vdiv_d` are the signed division intrinsics under test.
- `__m128i` stores both operands and expected quotient vectors.
- `ASSERTEQ_64` validates outputs after each intrinsic call.

## Control Flow
- `main` is a long sequence of independent division cases.
- Each case writes exact lane payloads into `op0` and `op1`, computes one `vdiv` variant, and compares against a precomputed result.
- The selected cases intentionally hit identity cases, all-zero numerators, division by `-1`, exact self-division, and irregular mixed-lane data.

## Dependencies
- Uses `lsxintrin.h` and `../simd_correctness_check.h`.
- Built with `-mlsx -w -fno-strict-aliasing`.

## Integration Points
- Validates the signed division intrinsic mapping in GCC's LoongArch LSX testsuite.
- Because division semantics can differ across signed and unsigned forms, this file specifically anchors the signed path.

## Risks
- Division edge cases are architecture-sensitive, so handwritten expected values need careful review.
- The filename only suggests division, but the test's real value comes from the variety of lane widths inside one file; a future split could improve diagnostics.

## Test/Build Signals
- Requires LSX-enabled compilation.
- Runtime correctness is signaled solely by `ASSERTEQ_64` outcomes.
- No assembler scans are present, so the test does not constrain exact instruction scheduling or pattern shape.
