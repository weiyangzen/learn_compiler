# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sshr64_1.c

## Purpose
This file is a runtime correctness test for NEON signed right shifts on 64-bit lanes. It checks edge cases such as a shift count equal to the element width and confirms that a zero shift is not lowered to an illegal `sshr ... #0`.

## Important APIs/Data Structures
- Direct includes: `arm_neon.h`.
- Named functions in this file: `test_sshr64`, `test_sshr64_neg`, `test_other`, `test_other_neg`, `test_no_sshr0`, `main`.
- Key callable APIs are intrinsics `vcreate_s64`, `vshr_n_s64`, `vget_lane_s64`.

## Control Flow
This file has executable control flow driven by `main`, which runs the scenario and aborts on the first mismatch or unexpected path. It also defines helper routines such as `test_sshr64`, `test_sshr64_neg`, `test_other`, `test_other_neg`, and 1 more.

## Dependencies
- Quoted includes: `arm_neon.h` is a direct local include.
- External linkage points referenced from this file include `extern void abort (void)`.

## Integration Points
DejaGNU assembler scans are used as the integration contract with the AArch64 backend.

## Risks
- The test is intentionally sensitive to exact code shape. Benign backend rewrites, register-allocation differences, or mnemonic spelling changes can break it.
- Runtime tests require execution on a suitable AArch64 target; failures can come from environment or ABI issues as well as compiler regressions.

## Test/Build Signals
- Mode: `run`.
- Configuration signals: options `-O3 --save-temps`.
- Final verification: 1 negative assembler scan(s).
