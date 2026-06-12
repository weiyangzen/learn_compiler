# Research: sources/gcc/gcc/testsuite/gcc.target/i386/amx-check.h

## Purpose
This file is a run-time test harness/helper header for x86 feature-gated runtime validation. Rather than being a standalone testcase body, it supplies shared setup, gating, and reference helpers consumed by multiple nearby tests.

## Important APIs/Data Structures
- acts as the AMX harness and data model, handling Linux permission requests, tile configuration setup, register initialization, and result comparison.
- The central APIs are the target intrinsics `_MASK_XTILE`, `_MASK_XTILECFG`, `_MASK_XTILEDATA`, `_TEST`, `__attribute__`, `__builtin_cpu_supports`, `_amx`, `_float_tile_register`, `_pair_tile_register`, `_pair_tile_src`, and additional target intrinsics, which are the direct surface being validated.
- Key callable units in the file are `request_perm_xtile_data()`, `init_tile_config()`, `init_tile_src()`, `zero_tile_src()`, `zero_pair_tile_src()`, `check_tile_config()`, `check_tile_register()`, `check_float_tile_register()`, which embody the operation sequence the test wants GCC to lower.
- Important data structures include `__tile_config`, `__union_tile_config`, `__tile`, `__tilepair`, used to pin down layout, ABI, or tile/register state.
- Macros such as `AMX_CHECK_H_INCLUDED`, `XFEATURE_XTILECFG`, `XFEATURE_XTILEDATA`, `XFEATURE_MASK_XTILECFG`, `XFEATURE_MASK_XTILEDATA`, `XFEATURE_MASK_XTILE`, `ARCH_GET_XCOMP_PERM`, `ARCH_REQ_XCOMP_PERM` parameterize repeated cases or rename the test entrypoint for shared harness code.

## Control Flow
- The header builds a reusable flow: request AMX permissions on Linux, load tile configuration, initialize synthetic tile buffers, execute tile operations in includers, then compare stored tile state against memory-side references.

## Dependencies
- Direct source dependencies are `stdlib.h` (abort and basic runtime support), `string.h` (memcmp or memset helpers for runtime verification), `stdint.h` (fixed-width integer types used in instruction-width-specific checks), `unistd.h` (Linux syscall declarations used by AMX permission setup), `sys/syscall.h` (raw syscall numbers for `arch_prctl`-based AMX enablement), `stdio.h`, `cpuid.h` (runtime CPUID helpers used to gate feature-dependent execution).

## Integration Points
- The primary integration point is the GCC testsuite harness: `dg-do`, `dg-options`, `dg-require-effective-target`, and `dg-final` directives tell DejaGnu how to build and judge the file.
- It also integrates with GCC’s x86 builtin/intrinsic mapping layer, because the source-level intrinsic calls must lower to the instruction family named by the testcase.
- Function attributes in the source intentionally couple the testcase to backend decisions such as inlining, interrupt handling, register preservation, or optimization level.

## Risks
- AMX tests are sensitive to host capability, OS permission state, and exact tile-state conventions, so failures may reflect environment drift as well as compiler regressions.

## Test/Build Signals
- The file relies mainly on successful compilation in the configured target mode as its pass condition.
