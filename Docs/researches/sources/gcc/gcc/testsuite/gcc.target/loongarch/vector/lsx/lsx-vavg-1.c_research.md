# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lsx/lsx-vavg-1.c

## Purpose
This file is the signed average regression for LSX vectors. It verifies that `vavg` intrinsics compute signed lane-wise averages across byte, halfword, word, and doubleword widths.

## Important APIs and Data Structures
- `__lsx_vavg_b`
- `__lsx_vavg_h`
- `__lsx_vavg_w`
- `__lsx_vavg_d`
- `__m128i` vectors hold operands, expected results, and outputs.
- `ASSERTEQ_64` drives validation.

## Control Flow
The file is structured as four straight-line sections, one per element width. Every case writes literal operand patterns, computes a signed average, and checks the exact 128-bit result. The test values emphasize signed behavior: negative-looking bit patterns, odd/even midpoint rounding behavior, all-zero and all-one baselines, and mixed-sign cases. There are no loops; the repetition is explicit to keep the failing line number precise.

## Dependencies
- `../simd_correctness_check.h`
- `<lsxintrin.h>`
- DejaGNU build flags: `-mlsx -w -fno-strict-aliasing`

## Integration Points
The file ties into GCC's LSX runtime tests, ensuring the intrinsic frontend and backend both agree on signed average semantics for all scalar lane widths exposed by LSX.

## Risks
- Average rounding rules are encoded by expected constants, not explained in comments, so semantic intent must be inferred.
- The test is runtime-only and does not confirm which exact instruction encoding was emitted.
- The repeated generated scaffold and unused locals can hide the meaningful per-width grouping.

## Test/Build Signals
- Requires successful compilation with LSX enabled.
- Runtime assertions provide the correctness signal.
- Because both positive and negative patterns are used, signedness regressions should be caught quickly.
