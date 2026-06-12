# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/subs.c

## Purpose
This file covers AArch64 subtraction-and-flags combining. It checks whether GCC uses `subs` when the subtraction result feeds a compatible condition, and avoids `subs` when a plain `sub` plus a different comparison semantics is required.

## Important APIs/Data Structures
- Named functions in this file: `foo`, `foo2`.
- Important data declarations include typedefs `s64`.
- The expected low-level instruction vocabulary is anchored by `subs`.

## Control Flow
The source contains explicit control-flow scaffolding in the form of 2 conditional check(s), 1 `do` block(s). Those branches are intentional: they force GCC to either preserve semantics while combining instructions or to emit a precise prologue/runtime sequence.

## Dependencies
- - The file depends primarily on the AArch64 target backend and the DejaGNU testsuite harness.

## Integration Points
DejaGNU assembler scans are used as the integration contract with the AArch64 backend. the integration point is the backend combiner/peephole/store-merging pipeline rather than a runtime library surface.

## Risks
- The test is intentionally sensitive to exact code shape. Benign backend rewrites, register-allocation differences, or mnemonic spelling changes can break it.

## Test/Build Signals
- Mode: `compile`.
- Configuration signals: options `-O2`.
- Final verification: 2 direct assembler presence check(s).
