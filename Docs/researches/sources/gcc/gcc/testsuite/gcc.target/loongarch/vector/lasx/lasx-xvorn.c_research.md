# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lasx/lasx-xvorn.c

## Purpose
This file validates the LASX `xvorn` intrinsic, which computes `op0 | ~op1`. It covers the noncommutative logical-orn variant that differs semantically from both OR and NOR, making operand order important.

## Important APIs/Data Structures
- `__lasx_xvorn_v`: vector OR-with-inverted-second-operand intrinsic under test.
- `__m256i`: raw 256-bit storage for packed bit patterns.
- `ASSERTEQ_64`: chunk-wise result checker from the shared helper header.

## Control Flow
The file follows the standard harness pattern:
1. Seed `op0`, `op1`, and expected result.
2. Call `__lasx_xvorn_v`.
3. Compare the whole vector.

The cases emphasize operand-order sensitivity by mixing zeros, all ones, dissimilar masks, and irregular constants. Many examples are easy to reason about logically, which makes them useful for catching accidental implementation as OR, NOR, or inversion of the wrong operand.

## Dependencies
- `../simd_correctness_check.h`
- `<lasxintrin.h>`
- DejaGnu options `-mlasx -w -fno-strict-aliasing`

## Integration Points
- Completes the logical binary-op coverage set alongside `xvor` and `xvnor`.
- Exercises a builtin whose semantics are asymmetric, helping the GCC backend catch operand-order regressions.
- Integrates with the common LoongArch SIMD runtime assertion framework and standalone testsuite executable model.

## Risks
- As with other logical tests, no scan-assembler rule proves exact opcode choice.
- The oracle values are packed hex constants without explanatory comments, so debugging a failure still requires bit-level analysis.
- The file checks representative patterns, but unusual cancellation cases could still be missing.

## Test/Build Signals
- Positive signal: compile with `-mlasx`, run, and return `0`.
- Negative signal: `ASSERTEQ_64` reports the failing source line and 64-bit chunk mismatch, then aborts.
- The architecture dependency is explicit through the LASX intrinsic header and compiler options.
