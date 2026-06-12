# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lsx/lsx-vfclass_d.c

## Purpose
This runtime test validates `__lsx_vfclass_d`, which classifies double-precision floating-point lanes into IEEE classes and returns per-lane bitmasks describing the class.

## Important APIs/Data Structures
- `__lsx_vfclass_d` is the only intrinsic under test.
- Inputs are stored in `__m128d`; outputs are captured in `__m128i` because classification returns integer masks.
- `ASSERTEQ_64` checks exact mask values such as `0x100`, `0x200`, `0x2`, `0x8`, and `0x80`.

## Control Flow
- `main` steps through a compact list of raw double payloads.
- Each case sets both lanes to specific bit patterns representing zeros, negative NaN-like patterns, infinities/subnormals/normals, then calls `__lsx_vfclass_d`.
- The expected vector encodes one classification bitmask per 64-bit lane.

## Dependencies
- Requires `lsxintrin.h` and the shared SIMD check header.
- Uses `-mlsx -w -fno-strict-aliasing`.

## Integration Points
- Provides semantic coverage for LSX floating classification support, which is important for compiler builtins and library code that reason about special floating values.
- Bridges raw IEEE payload handling with integer-mask results in the backend.

## Risks
- Classification mask meanings are not documented inline, so the file relies on maintainers knowing the LSX/IEEE mapping.
- Limited case count means it is a focused spot-check rather than exhaustive classification coverage.

## Test/Build Signals
- Needs LSX support at compile time.
- Runtime pass/fail comes from `ASSERTEQ_64`.
- No code-shape assertions appear in this file.
