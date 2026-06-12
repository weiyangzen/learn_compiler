# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/struct_cpy.c

## Purpose
This file tests how AArch64 handles aggregate copies, returns, or zero-initialization. It exists to pin ABI-sensitive lowering decisions for small structs and NEON aggregate types.

## Important APIs/Data Structures
- Important data declarations include structs `struct1`, `struct2`, `struct3`, `struct4`, `struct5`, `struct6`, and 11 more.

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
- Final verification: 4 assembler count check(s).
