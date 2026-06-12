# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve-neon-modes_3.c

## Purpose
This file checks how 128-bit GNU vector modes are lowered when SVE or SVE2 is available. The point is to verify that ordinary vector arithmetic can use SVE instructions for NEON-sized modes under the requested architecture level.

## Important APIs/Data Structures
- Named functions in this file: `food`, `fooud`, `foos`, `foous`.
- Key callable APIs are intrinsics `vector_size`.
- Important data declarations include typedefs `v2di`, `v2udi`, `v4si`, `v4usi`.
- The expected low-level instruction vocabulary is anchored by `food`, `ptrue`, `sdiv`, `ret`, `fooud`, `udiv`, and 2 more.

## Control Flow
The source contains explicit control-flow scaffolding in the form of 1 `do` block(s). Those branches are intentional: they force GCC to either preserve semantics while combining instructions or to emit a precise prologue/runtime sequence.

## Dependencies
- - The file depends primarily on the AArch64 target backend and the DejaGNU testsuite harness.

## Integration Points
The source is wired into the GCC testsuite through `check-function-bodies`, so the regex comments immediately above each function are the primary specification for backend output.

## Risks
- The test is intentionally sensitive to exact code shape. Benign backend rewrites, register-allocation differences, or mnemonic spelling changes can break it.

## Test/Build Signals
- Mode: `compile`.
- Configuration signals: options `-O -march=armv8.2-a+sve`.
- Final verification: inline regex body checking.
