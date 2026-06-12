# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/subs3.c

## Purpose
This file covers AArch64 subtraction-and-flags combining. It checks whether GCC uses `subs` when the subtraction result feeds a compatible condition, and avoids `subs` when a plain `sub` plus a different comparison semantics is required.

## Important APIs/Data Structures
- Named functions in this file: `subs_ext`, `subs_shift_ext`, `main`.
- Important data declarations include typedefs `s64`.
- The expected low-level instruction vocabulary is anchored by `subs`.

## Control Flow
This file has executable control flow driven by `main`, which runs the scenario and aborts on the first mismatch or unexpected path. It also defines helper routines such as `subs_ext`, `subs_shift_ext`.

## Dependencies
- External linkage points referenced from this file include `extern void abort (void)`.

## Integration Points
DejaGNU assembler scans are used as the integration contract with the AArch64 backend. the integration point is the backend combiner/peephole/store-merging pipeline rather than a runtime library surface.

## Risks
- The test is intentionally sensitive to exact code shape. Benign backend rewrites, register-allocation differences, or mnemonic spelling changes can break it.
- Runtime tests require execution on a suitable AArch64 target; failures can come from environment or ABI issues as well as compiler regressions.

## Test/Build Signals
- Mode: `run`.
- Configuration signals: options `-O2 --save-temps -fno-inline`.
- Final verification: 1 assembler count check(s).
