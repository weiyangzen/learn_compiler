# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lasx/lasx-xvfsqrt_s.c

## Purpose
This file is the single-precision counterpart to `lasx-xvfsqrt_d.c`. It verifies LASX square root, reciprocal square root, and reciprocal intrinsics over 32-bit float lanes using exact hexadecimal expectations.

## Important APIs/Data Structures
- `__lasx_xvfsqrt_s`
- `__lasx_xvfrsqrt_s`
- `__lasx_xvfrecip_s`
- `__m256` is the active vector type.
- Lane values are written as 32-bit integers to preserve exact single-precision encodings.
- `ASSERTEQ_32(__LINE__, expected, actual)` performs per-lane equality checks.

## Control Flow
`main` is a straight sequence of fixture-driven checks. The file starts with `xvfsqrt_s`, continues with `xvfrsqrt_s`, and ends with `xvfrecip_s`. Each fixture writes eight 32-bit operand lanes, writes eight expected lanes, executes one intrinsic call, and asserts exact equality.

The lack of loops or helper wrappers is deliberate: each fixture is self-contained and easy to isolate when a regression occurs.

## Dependencies
- `../simd_correctness_check.h`
- `<lasxintrin.h>`
- DejaGnu directive: `/* { dg-options "-mlasx -w -fno-strict-aliasing" } */`

## Integration Points
This file plugs into GCC's LoongArch LASX regression suite as the float-width coverage for the sqrt/rsqrt/reciprocal intrinsic family. It complements the double-width test and depends on the same shared assertion and intrinsic-header infrastructure.

## Risks
- Many fixtures use raw encodings that are only recognizable as zeros, infinities, NaNs, or unusual payloads if the reader decodes IEEE-754 values mentally.
- The reciprocal and reciprocal-square-root sections contain many repeated zero-to-infinity expectations; that is useful for edge-case coverage but makes the file visually repetitive.
- Fixture correctness is fragile because a one-bit mistake in a hex constant changes the semantic class of the test input.

## Test/Build Signals
- Build signal: LASX-enabled compilation must succeed.
- Runtime signal: exact 32-bit lane equality across all three intrinsic families.
- Coverage signal: the file stresses normal numbers, zeros, negative encodings, NaN propagation, and infinity-producing reciprocal behavior.
