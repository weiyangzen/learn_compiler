# Research: sources/gcc/gcc/testsuite/gcc.target/i386/amxfp8-asmintel-1.c

## Purpose
This file is a run-time AMX FP8 intrinsic testcase for low-precision tile arithmetic and special-value handling. It verifies success by scanning assembly or dump output for specific backend patterns.

## Important APIs/Data Structures
- The central APIs are the target intrinsics `_tile_dpbf8ps`, `_tile_dpbhf8ps`, `_tile_dphbf8ps`, `_tile_dphf8ps`, which are the direct surface being validated.
- Key callable units in the file are `TEST()`, which embody the operation sequence the test wants GCC to lower.
- Macros such as `TMM1`, `TMM2`, `TMM3` parameterize repeated cases or rename the test entrypoint for shared harness code.

## Control Flow
- The testcase uses 1 loop construct(s) to drive repeated operations or select expected/unsupported paths.
- Execution centers on `TEST()`, with each function isolating one code-generation scenario.
- For non-runtime confirmation, DejaGnu `dg-final` scans act as the final decision point by matching emitted assembly or dump text.

## Dependencies
- Direct source dependencies are `immintrin.h` (Intel SIMD/AMX intrinsic declarations).
- Build-time dependencies include target gating via `dg-require-effective-target masm_intel ` and explicit compiler mode selection via `dg-options "-O2 -mamx-fp16 -masm=intel" `.

## Integration Points
- The primary integration point is the GCC testsuite harness: `dg-do`, `dg-options`, `dg-require-effective-target`, and `dg-final` directives tell DejaGnu how to build and judge the file.
- It also integrates with GCC’s x86 builtin/intrinsic mapping layer, because the source-level intrinsic calls must lower to the instruction family named by the testcase.

## Risks
- AMX tests are sensitive to host capability, OS permission state, and exact tile-state conventions, so failures may reflect environment drift as well as compiler regressions.
- Assembly/dump scans may need adjustment when instruction scheduling, alternative canonical mnemonics, or dump formatting changes without breaking correctness.

## Test/Build Signals
- Build flags: `dg-options "-O2 -mamx-fp16 -masm=intel" `.
- Target prerequisites: `dg-require-effective-target masm_intel `.
- Post-build checks: `scan-assembler "tdpbf8ps\[ \\t]+\[^\n%\]*tmm1+\[^\n%\]*tmm2+\[^\n%\]*tmm3"`; `scan-assembler "tdpbhf8ps\[ \\t]+\[^\n%\]*tmm1+\[^\n%\]*tmm2+\[^\n%\]*tmm3"`; `scan-assembler "tdphbf8ps\[ \\t]+\[^\n%\]*tmm1+\[^\n%\]*tmm2+\[^\n%\]*tmm3"`; `scan-assembler "tdphf8ps\[ \\t]+\[^\n%\]*tmm1+\[^\n%\]*tmm2+\[^\n%\]*tmm3"`.
