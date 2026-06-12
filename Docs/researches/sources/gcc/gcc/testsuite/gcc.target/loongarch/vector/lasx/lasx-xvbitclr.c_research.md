# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lasx/lasx-xvbitclr.c

## Purpose
This GCC testsuite program validates LASX variable-index bit-clear intrinsics for byte, halfword, word, and doubleword element widths. It is a target-specific correctness test intended to catch backend lowering or code generation mistakes for `xvbitclr.*`.

## Important APIs/data structures
- `__lasx_xvbitclr_b`, `__lasx_xvbitclr_h`, `__lasx_xvbitclr_w`, `__lasx_xvbitclr_d`: LASX intrinsics under test.
- `__m256i`: primary 256-bit integer vector container used for operands, results, and expected values.
- `ASSERTEQ_64(__LINE__, expected, actual)`: harness macro from `../simd_correctness_check.h` that compares 256-bit results on 64-bit chunks and tags failures with the source line.
- `dg-options "-mlasx -w -fno-strict-aliasing"`: DejaGnu compile directive enabling LASX, suppressing warnings, and avoiding aliasing-based rewrites.

## Control flow
`main` is a straight-line sequence of table-driven cases with no loops or branches in the test logic. Each case populates `__m256i_op0` and `__m256i_op1` by writing four 64-bit lanes through pointer casts, seeds `__m256i_result` with the expected post-clear bits, invokes one `__lasx_xvbitclr_*` intrinsic, and immediately checks the output with `ASSERTEQ_64`. The file contains 41 assertions, covering all four element widths and many boundary-style index patterns such as zeros, all-ones masks, and mixed per-lane selectors.

## Dependencies
- `../simd_correctness_check.h` for assertion support.
- `<lasxintrin.h>` for LASX vector types and intrinsic declarations.
- GCC DejaGnu target-test infrastructure, which interprets the `dg-options` header and compiles the file for LoongArch LASX targets.

## Integration points
The file integrates with the GCC target testsuite under `gcc.target/loongarch/vector/lasx`, so it runs as part of regression coverage for the LoongArch backend. Its intrinsic calls exercise compiler builtin mapping, operand typing, immediate/register selection rules for variable-index forms, and final instruction emission for LASX bit-clear operations.

## Risks
- The test uses type-punning writes like `*((unsigned long *)&__m256i_op0[i])`, so it depends on the harness compile flags and the target vector layout assumptions remaining compatible.
- Coverage is example-based rather than exhaustive; a backend bug affecting untested index values or optimization phases could still escape.
- The many unused scalar and floating-vector locals are inherited boilerplate, which can hide the truly relevant state during maintenance.

## Test/build signals
- Compile signal: requires a compiler configuration that accepts `-mlasx` and exposes `<lasxintrin.h>`.
- Runtime/pass signal: every `ASSERTEQ_64` call must succeed; any mismatch reports the failing source line.
- Coverage signal: 41 assertions across `_b/_h/_w/_d` forms indicate this file is one of the denser correctness probes in the LASX bit-manipulation subset.
