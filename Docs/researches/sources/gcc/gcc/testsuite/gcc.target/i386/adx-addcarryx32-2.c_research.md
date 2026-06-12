# Research: sources/gcc/gcc/testsuite/gcc.target/i386/adx-addcarryx32-2.c

## Purpose
This file is a run-time ADX intrinsic testcase that checks x86 carry/borrow builtins and emitted instructions. It verifies behavior by executing the produced code and aborting on mismatches.

## Important APIs/Data Structures
- The central APIs are the target intrinsics `_addcarry_u32`, `_addcarryx_u32`, `_subborrow_u32`, `_test`, which are the direct surface being validated.
- Key callable units in the file are `adx_test()`, which embody the operation sequence the test wants GCC to lower.

## Control Flow
- The testcase uses 1 loop construct(s) and 3 conditional branch(es) to drive repeated operations or select expected/unsupported paths.
- Execution centers on `adx_test()`, with each function isolating one code-generation scenario.
- Runtime validation ends in `abort()` when a computed register, tile, or memory result diverges from the precomputed reference.

## Dependencies
- Direct source dependencies are `x86intrin.h` (x86 intrinsic declarations for target builtins), `adx-check.h`.
- Build-time dependencies include target gating via `dg-require-effective-target adx ` and explicit compiler mode selection via `dg-options "-madx -O2" `.

## Integration Points
- The primary integration point is the GCC testsuite harness: `dg-do`, `dg-options`, `dg-require-effective-target`, and `dg-final` directives tell DejaGnu how to build and judge the file.
- It integrates with nearby helper headers: `adx-check.h`, which supply shared feature gating, data setup, or verification routines.
- It also integrates with GCC’s x86 builtin/intrinsic mapping layer, because the source-level intrinsic calls must lower to the instruction family named by the testcase.

## Risks
- Feature-gated intrinsic tests can silently skip on unsupported hosts, which avoids false negatives but also reduces exercised coverage outside capable machines.

## Test/Build Signals
- Test mode: `dg-do run `.
- Build flags: `dg-options "-madx -O2" `.
- Target prerequisites: `dg-require-effective-target adx `.
- Runtime signal: success is silent, while mismatched results trip `abort()` or a memory comparison failure.
