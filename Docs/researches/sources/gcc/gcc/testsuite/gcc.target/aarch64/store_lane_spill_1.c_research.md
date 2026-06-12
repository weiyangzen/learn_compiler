# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/store_lane_spill_1.c

## Purpose
This file exercises AArch64 store lowering choices. It is meant to prove that GCC picks the intended scalar, pair, or vector store form for the exact memory pattern encoded in the source.

## Important APIs/Data Structures
- Named functions in this file: `f`.
- Target-sensitive pragmas/attributes appear via `#pragma GCC target "+nosve"`.

## Control Flow
Control flow is loop-centric: the file contains 1 `for` loop(s). Those loops are the main driver for the optimizer or vectorizer pattern being tested.

## Dependencies
- Compilation depends on explicit target feature selection: #pragma GCC target "+nosve".

## Integration Points
DejaGNU assembler scans are used as the integration contract with the AArch64 backend. the integration point is the backend combiner/peephole/store-merging pipeline rather than a runtime library surface.

## Risks
- The test is intentionally sensitive to exact code shape. Benign backend rewrites, register-allocation differences, or mnemonic spelling changes can break it.

## Test/Build Signals
- Mode: `compile`.
- Configuration signals: options `-O2 -ftree-vectorize`.
- Final verification: 1 negative assembler scan(s).
