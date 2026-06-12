# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/stp_vec_128_1.c

## Purpose
This file is part of the AArch64 store-pair policy coverage. It checks when adjacent stores should or should not be combined into `stp`, based on alignment, offset legality, vector width, and the explicit `aarch64-stp-policy` setting.

## Important APIs/Data Structures
- Named functions in this file: `bar`.
- Important data declarations include typedefs `int32x4_t`.
- The expected low-level instruction vocabulary is anchored by `stp`.

## Control Flow
Control flow is loop-centric: the file contains 1 `for` loop(s). Those loops are the main driver for the optimizer or vectorizer pattern being tested.

## Dependencies
- - The file depends primarily on the AArch64 target backend and the DejaGNU testsuite harness.

## Integration Points
DejaGNU assembler scans are used as the integration contract with the AArch64 backend. the integration point is the backend combiner/peephole/store-merging pipeline rather than a runtime library surface.

## Risks
- The test is intentionally sensitive to exact code shape. Benign backend rewrites, register-allocation differences, or mnemonic spelling changes can break it.

## Test/Build Signals
- Mode: `compile`.
- Configuration signals: options `-Ofast -moverride=tune=none`.
- Final verification: 1 direct assembler presence check(s).
