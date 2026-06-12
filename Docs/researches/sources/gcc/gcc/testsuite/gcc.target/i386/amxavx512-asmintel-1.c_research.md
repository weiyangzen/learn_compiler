# Research: sources/gcc/gcc/testsuite/gcc.target/i386/amxavx512-asmintel-1.c

## Purpose
This file is a run-time AMX-AVX512 intrinsic testcase for row conversion or mixed tile/vector operations. It verifies success by scanning assembly or dump output for specific backend patterns.

## Important APIs/Data Structures
- The central APIs are the target intrinsics `_tile_cvtrowd2ps`, `_tile_cvtrowd2psi`, `_tile_cvtrowps2bf16h`, `_tile_cvtrowps2bf16hi`, `_tile_cvtrowps2bf16l`, `_tile_cvtrowps2bf16li`, `_tile_cvtrowps2phh`, `_tile_cvtrowps2phhi`, `_tile_cvtrowps2phl`, `_tile_cvtrowps2phli`, and additional target intrinsics, which are the direct surface being validated.
- Key callable units in the file are `TEST()`, which embody the operation sequence the test wants GCC to lower.

## Control Flow
- The testcase uses 1 loop construct(s) to drive repeated operations or select expected/unsupported paths.
- Execution centers on `TEST()`, with each function isolating one code-generation scenario.
- For non-runtime confirmation, DejaGnu `dg-final` scans act as the final decision point by matching emitted assembly or dump text.

## Dependencies
- Direct source dependencies are `immintrin.h` (Intel SIMD/AMX intrinsic declarations).
- Build-time dependencies include target gating via `dg-require-effective-target masm_intel ` and explicit compiler mode selection via `dg-options "-O2 -march=x86-64-v3 -mamx-avx512 -masm=intel" `.

## Integration Points
- The primary integration point is the GCC testsuite harness: `dg-do`, `dg-options`, `dg-require-effective-target`, and `dg-final` directives tell DejaGnu how to build and judge the file.
- It also integrates with GCC’s x86 builtin/intrinsic mapping layer, because the source-level intrinsic calls must lower to the instruction family named by the testcase.

## Risks
- AMX tests are sensitive to host capability, OS permission state, and exact tile-state conventions, so failures may reflect environment drift as well as compiler regressions.
- Assembly/dump scans may need adjustment when instruction scheduling, alternative canonical mnemonics, or dump formatting changes without breaking correctness.

## Test/Build Signals
- Build flags: `dg-options "-O2 -march=x86-64-v3 -mamx-avx512 -masm=intel" `.
- Target prerequisites: `dg-require-effective-target masm_intel `.
- Post-build checks: `scan-assembler-times "tcvtrowd2ps\[ \\t]+\[^\n\]*zmm\[0-9\]+\[^\n\]*tmm1+\[^\n\]*" 2`; `scan-assembler-times "tcvtrowps2bf16h\[ \\t]+\[^\n\]*zmm\[0-9\]+\[^\n\]*tmm1+\[^\n\]*" 2`; `scan-assembler-times "tcvtrowps2bf16l\[ \\t]+\[^\n\]*zmm\[0-9\]+\[^\n\]*tmm1+\[^\n\]*" 2`; `scan-assembler-times "tcvtrowps2phh\[ \\t]+\[^\n\]*zmm\[0-9\]+\[^\n\]*tmm1+\[^\n\]*" 2`; `scan-assembler-times "tcvtrowps2phl\[ \\t]+\[^\n\]*zmm\[0-9\]+\[^\n\]*tmm1+\[^\n\]*" 2`; `scan-assembler-times "tilemovrow\[ \\t]+\[^\n\]*zmm\[0-9\]+\[^\n\]*tmm1+\[^\n\]*" 2`.
