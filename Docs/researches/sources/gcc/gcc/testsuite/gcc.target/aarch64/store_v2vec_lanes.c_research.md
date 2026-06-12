# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/store_v2vec_lanes.c

## Purpose
This file exercises AArch64 store lowering choices. It is meant to prove that GCC picks the intended scalar, pair, or vector store form for the exact memory pattern encoded in the source.

## Important APIs/Data Structures
- Named functions in this file: `construct_lane_1`, `construct_lane_2`, `construct_lane_3`, `construct_lane_4`.
- Key callable APIs are intrinsics `vector_size`.
- Important data declarations include typedefs `v2di`, `v2df`.
- The expected low-level instruction vocabulary is anchored by `stp`, `ins`.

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
- Configuration signals: options `-O2 -fno-tree-vectorize`.
- Final verification: 2 assembler count check(s), 1 negative assembler scan(s).
