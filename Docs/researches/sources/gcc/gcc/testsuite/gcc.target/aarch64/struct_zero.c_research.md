# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/struct_zero.c

## Purpose
This file tests how AArch64 handles aggregate copies, returns, or zero-initialization. It exists to pin ABI-sensitive lowering decisions for small structs and NEON aggregate types.

## Important APIs/Data Structures
- Direct includes: `<arm_neon.h>`.
- Named functions in this file: `test_s8`, `test_u8`, `test_p8`, `test_s16`, `test_u16`, `test_p16`, and 9 more.

## Control Flow
Control flow is otherwise straight-line across 15 local function definition(s). The interesting behavior comes from data layout, calling convention, or instruction selection rather than branching.

## Dependencies
- System/compiler headers used here are `<arm_neon.h>`.

## Integration Points
DejaGNU assembler scans are used as the integration contract with the AArch64 backend.

## Risks
- The test is intentionally sensitive to exact code shape. Benign backend rewrites, register-allocation differences, or mnemonic spelling changes can break it.

## Test/Build Signals
- Mode: no direct `dg-do` directive in this file; it is consumed or parameterized by other tests.
- Configuration signals: options `-O2`.
- Final verification: 1 assembler count check(s).
