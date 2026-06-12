# Research: sources/gcc/gcc/testsuite/gcc.target/i386/amxint8-dpbusd-2.c

## Purpose
This file is a run-time AMX INT8 intrinsic testcase for tile dot-product instructions. It verifies behavior by executing the produced code and aborting on mismatches.

## Important APIs/Data Structures
- The central APIs are the target intrinsics `_amx_int8_dpbusd`, `_i32_max_tile_buffer`, `_matrix_dpbusd`, `_tile_config`, `_tile_dpbusd`, `_tile_reg_and_src`, `_tile_reg_and_src_with_buffer`, `_tile_register`, `_tile_stored`, which are the direct surface being validated.
- Key callable units in the file are `init_i32_max_tile_buffer()`, `calc_matrix_dpbusd()`, `test_amx_int8_dpbusd()`, which embody the operation sequence the test wants GCC to lower.
- Macros such as `AMX_INT8`, `DO_TEST` parameterize repeated cases or rename the test entrypoint for shared harness code.

## Control Flow
- The testcase uses 7 loop construct(s) and 1 conditional branch(es) to drive repeated operations or select expected/unsupported paths.
- Execution centers on `init_i32_max_tile_buffer()`, `calc_matrix_dpbusd()`, `test_amx_int8_dpbusd()`, with each function isolating one code-generation scenario.
- Runtime validation ends in `abort()` when a computed register, tile, or memory result diverges from the precomputed reference.

## Dependencies
- Direct source dependencies are `immintrin.h` (Intel SIMD/AMX intrinsic declarations), `amx-check.h`.
- Build-time dependencies include target gating via `dg-require-effective-target amx_int8 ` and explicit compiler mode selection via `dg-options "-O2 -mamx-int8" `.

## Integration Points
- The primary integration point is the GCC testsuite harness: `dg-do`, `dg-options`, `dg-require-effective-target`, and `dg-final` directives tell DejaGnu how to build and judge the file.
- It integrates with nearby helper headers: `amx-check.h`, which supply shared feature gating, data setup, or verification routines.
- It also integrates with GCC’s x86 builtin/intrinsic mapping layer, because the source-level intrinsic calls must lower to the instruction family named by the testcase.

## Risks
- AMX tests are sensitive to host capability, OS permission state, and exact tile-state conventions, so failures may reflect environment drift as well as compiler regressions.

## Test/Build Signals
- Build flags: `dg-options "-O2 -mamx-int8" `.
- Target prerequisites: `dg-require-effective-target amx_int8 `.
- Runtime signal: success is silent, while mismatched results trip `abort()` or a memory comparison failure.
