# Research: sources/gcc/gcc/testsuite/gcc.target/i386/adx-addcarryx32-3.c

## Purpose
This file is a compile-only ADX intrinsic testcase that checks x86 carry/borrow builtins and emitted instructions. It verifies success by scanning assembly or dump output for specific backend patterns.

## Important APIs/Data Structures
- The central APIs are the target intrinsics `_addcarry_u32`, `_addcarryx_u32`, `_subborrow_u32`, `_test`, which are the direct surface being validated.
- Key callable units in the file are `adx_test()`, which embody the operation sequence the test wants GCC to lower.

## Control Flow
- The testcase uses 1 loop construct(s) to drive repeated operations or select expected/unsupported paths.
- Execution centers on `adx_test()`, with each function isolating one code-generation scenario.
- For non-runtime confirmation, DejaGnu `dg-final` scans act as the final decision point by matching emitted assembly or dump text.

## Dependencies
- Direct source dependencies are `x86intrin.h` (x86 intrinsic declarations for target builtins).
- Build-time dependencies include explicit compiler mode selection via `dg-options "-mno-adx -O2" `.

## Integration Points
- The primary integration point is the GCC testsuite harness: `dg-do`, `dg-options`, `dg-require-effective-target`, and `dg-final` directives tell DejaGnu how to build and judge the file.
- It also integrates with GCC’s x86 builtin/intrinsic mapping layer, because the source-level intrinsic calls must lower to the instruction family named by the testcase.

## Risks
- Feature-gated intrinsic tests can silently skip on unsupported hosts, which avoids false negatives but also reduces exercised coverage outside capable machines.
- Assembly/dump scans may need adjustment when instruction scheduling, alternative canonical mnemonics, or dump formatting changes without breaking correctness.

## Test/Build Signals
- Test mode: `dg-do compile `.
- Build flags: `dg-options "-mno-adx -O2" `.
- Post-build checks: `scan-assembler-times "adcl" 2`; `scan-assembler-times "sbbl" 1`.
