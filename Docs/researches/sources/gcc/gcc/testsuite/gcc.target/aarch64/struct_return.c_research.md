# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/struct_return.c

## Purpose
This file tests how AArch64 handles aggregate copies, returns, or zero-initialization. It exists to pin ABI-sensitive lowering decisions for small structs and NEON aggregate types.

## Important APIs/Data Structures
- Named functions in this file: `foo`, `main`.
- Important data declarations include structs `s`.

## Control Flow
The source contains explicit control-flow scaffolding in the form of 1 `do` block(s). Those branches are intentional: they force GCC to either preserve semantics while combining instructions or to emit a precise prologue/runtime sequence.

## Dependencies
- - The file depends primarily on the AArch64 target backend and the DejaGNU testsuite harness.

## Integration Points
DejaGNU assembler scans are used as the integration contract with the AArch64 backend.

## Risks
- The test is intentionally sensitive to exact code shape. Benign backend rewrites, register-allocation differences, or mnemonic spelling changes can break it.

## Test/Build Signals
- Mode: `compile`.
- Configuration signals: options `-O2`.
- Final verification: 1 negative assembler scan(s).
