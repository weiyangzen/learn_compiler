# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/stp_always.c

## Purpose
This file is part of the AArch64 store-pair policy coverage. It checks when adjacent stores should or should not be combined into `stp`, based on alignment, offset legality, vector width, and the explicit `aarch64-stp-policy` setting.

## Important APIs/Data Structures
- Direct includes: `<stdlib.h>`, `<stdint.h>`.
- Named functions in this file: `stp_aligned_##TYPE`, `stp_unaligned_##TYPE`, `stp_aligned_adjust_##TYPE`, `stp_unaligned_adjust_##TYPE`.
- Key callable APIs are intrinsics `vector_size`.
- Important data declarations include typedefs `v4si`.

## Control Flow
Control flow is otherwise straight-line across 4 local function definition(s). The interesting behavior comes from data layout, calling convention, or instruction selection rather than branching.

## Dependencies
- System/compiler headers used here are `<stdlib.h>`, `<stdint.h>`.

## Integration Points
DejaGNU assembler scans are used as the integration contract with the AArch64 backend. the integration point is the backend combiner/peephole/store-merging pipeline rather than a runtime library surface.

## Risks
- The test is intentionally sensitive to exact code shape. Benign backend rewrites, register-allocation differences, or mnemonic spelling changes can break it.

## Test/Build Signals
- Mode: no direct `dg-do` directive in this file; it is consumed or parameterized by other tests.
- Configuration signals: options `-O2 --param=aarch64-stp-policy=always -mcpu=generic`.
- Final verification: 3 assembler count check(s).
