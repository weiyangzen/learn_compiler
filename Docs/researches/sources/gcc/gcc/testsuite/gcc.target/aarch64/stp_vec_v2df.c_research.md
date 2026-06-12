# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/stp_vec_v2df.c

## Purpose
This file is part of the AArch64 store-pair policy coverage. It checks when adjacent stores should or should not be combined into `stp`, based on alignment, offset legality, vector width, and the explicit `aarch64-stp-policy` setting.

## Important APIs/Data Structures
- Named functions in this file: `store_adjusted`.
- Key callable APIs are intrinsics `vector_size`.
- Important data declarations include typedefs `double`, `vec`.
- The expected low-level instruction vocabulary is anchored by `add`, `stp`, `str`.

## Control Flow
The source contains explicit control-flow scaffolding in the form of 1 `do` block(s). Those branches are intentional: they force GCC to either preserve semantics while combining instructions or to emit a precise prologue/runtime sequence.

## Dependencies
- - The file depends primarily on the AArch64 target backend and the DejaGNU testsuite harness.

## Integration Points
DejaGNU assembler scans are used as the integration contract with the AArch64 backend. the integration point is the backend combiner/peephole/store-merging pipeline rather than a runtime library surface.

## Risks
- The test is intentionally sensitive to exact code shape. Benign backend rewrites, register-allocation differences, or mnemonic spelling changes can break it.

## Test/Build Signals
- Mode: `compile`.
- Configuration signals: options `-O2`.
- Final verification: 1 negative assembler scan(s), 3 direct assembler presence check(s).
