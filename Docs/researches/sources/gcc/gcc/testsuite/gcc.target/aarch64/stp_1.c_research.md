# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/stp_1.c

## Purpose
This file is part of the AArch64 store-pair policy coverage. It checks when adjacent stores should or should not be combined into `stp`, based on alignment, offset legality, vector width, and the explicit `aarch64-stp-policy` setting.

## Important APIs/Data Structures
- Named functions in this file: `f1`, `f2`, `f3`, `f4`.
- The expected low-level instruction vocabulary is anchored by `tstp`.

## Control Flow
Control flow is otherwise straight-line across 4 local function definition(s). The interesting behavior comes from data layout, calling convention, or instruction selection rather than branching.

## Dependencies
- - The file depends primarily on the AArch64 target backend and the DejaGNU testsuite harness.

## Integration Points
DejaGNU assembler scans are used as the integration contract with the AArch64 backend. the integration point is the backend combiner/peephole/store-merging pipeline rather than a runtime library surface.

## Risks
- The test is intentionally sensitive to exact code shape. Benign backend rewrites, register-allocation differences, or mnemonic spelling changes can break it.

## Test/Build Signals
- Mode: no direct `dg-do` directive in this file; it is consumed or parameterized by other tests.
- Configuration signals: options `-O -fpeephole2`.
- Final verification: 1 assembler count check(s).
