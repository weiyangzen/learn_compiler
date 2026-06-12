# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lsx/lsx-vfnmadd_s.c

## Purpose
This source tests single-precision negated fused arithmetic using `__lsx_vfnmadd_s`. The observed portion strongly emphasizes sign inversion, NaN/Inf handling, zero behavior, and mixed-lane regression patterns for four float lanes.

## Important APIs/Data Structures
- `__lsx_vfnmadd_s(__m128, __m128, __m128)`: negated fused multiply-add on float lanes.
- `__m128`: stores four float lanes for operands and expected results.
- `ASSERTEQ_32(__LINE__, expected, actual)`: verifies exact 32-bit lane outputs.
- Raw `int *` lane writes preserve exact float payloads and sign bits.

## Control Flow
- `main` uses the standard LSX testsuite scaffold with many unused generic locals.
- Cases are written out explicitly: initialize three source vectors, initialize expected vector, call intrinsic, assert result.
- The file is a straight-line regression list with no loops or abstraction.

## Dependencies
- `../simd_correctness_check.h`.
- `<lsxintrin.h>`.
- GCC testsuite directives via `dg-options`.

## Integration Points
- Part of the LoongArch LSX GCC target suite.
- Exercises backend support for negated fused float arithmetic, which is distinct from ordinary fused add/sub lowering.
- The heavy use of exact payloads makes this file sensitive to code generation and runtime semantics, not just approximate math.

## Risks
- The tested patterns are intentionally opaque; the expected values cannot be reviewed meaningfully without decoding IEEE-754 behavior.
- The visible cases are focused on `vfnmadd_s`; if additional bundled operations exist later in the file, the filename alone would still be insufficient guidance.
- Bitwise result checks make the test robust for regressions but potentially brittle to special-value policy changes.

## Test/Build Signals
- Built with `-mlsx -w -fno-strict-aliasing`.
- Each intrinsic call is followed by `ASSERTEQ_32`, so failures are easy to localize.
- Passing means GCC accepts `__lsx_vfnmadd_s` and emits behavior matching the stored regression expectations.
