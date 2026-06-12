# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lsx/lsx-vmod-1.c

## Purpose
This file tests LSX vector modulo intrinsics for signed-looking byte, halfword, word, and doubleword lane widths. It checks that the compiler emits per-lane remainder behavior matching the embedded expected results. The file contains 26 assertions across 253 lines.

## Important APIs/Data Structures
- `__m128i`
- `__lsx_vmod_b`
- `__lsx_vmod_h`
- `__lsx_vmod_w`
- `__lsx_vmod_d`
- `ASSERTEQ_64`

Modulo is more behaviorally sensitive than max/min because divide-by-self, zero dividends, negative divisors, and mixed-sign operands can all matter. This file includes several of those patterns explicitly.

## Control Flow
The file is organized by width:
1. byte modulo tests
2. halfword modulo tests
3. word modulo tests
4. doubleword modulo tests

Every block follows the usual raw-write, intrinsic-call, exact-compare pattern. Many early cases intentionally set `op0 == op1` and expect zero vectors, which is a simple but useful invariant for remainder operations when the divisor is nonzero.

## Dependencies
- `../simd_correctness_check.h`
- `<lsxintrin.h>`
- DejaGnu options `-mlsx -w -fno-strict-aliasing`

Modulo also implicitly depends on the backend following the LSX signed remainder semantics for each lane width, though the file does not document those semantics in comments.

## Integration Points
This test integrates with GCC's LSX arithmetic lowering rather than compare/select lowering. It validates intrinsic availability, lowering of vector remainder operations, and runtime observation of exact per-lane outputs via the shared assertion harness.

## Risks
- Remainder semantics for negative operands are easy to misread without an external spec. The file encodes the oracle but does not explain it.
- The tests do not visibly document zero-divisor behavior; the chosen constants appear to avoid obviously undefined divisors in the checked lanes.
- As with the other files, raw vector chunk writes assume a particular representation and endian-aware interpretation by the harness.

## Test/Build Signals
- Compile signal for LSX modulo intrinsic support across four widths.
- Runtime signal for lane-wise remainder behavior on self-modulo, zero-dividend, and mixed-sign-like patterns.
- Higher diagnostic value than a trivial arithmetic test because modulo bugs often surface only on sign and divisor edge cases, several of which are represented here.
