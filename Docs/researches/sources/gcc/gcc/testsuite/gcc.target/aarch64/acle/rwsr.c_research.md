# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/acle/rwsr.c

## Purpose
Validates AArch64 ACLE/code-generation coverage for `__arm_rsr128, __arm_wsr128, __arm_rsr, __arm_rsrf, __arm_rsrp, ...`, usually by compiling small wrappers and checking emitted instructions, feature macros, or expected diagnostics.

## Important APIs/Data Structures
Primary intrinsic surface: `__arm_rsr128`, `__arm_wsr128`, `__arm_rsr`, `__arm_rsrf`, `__arm_rsrp`, `__arm_rsr64`, `__arm_rsrf64`, `__arm_wsr`, `__arm_wsrp`, `__arm_wsr64`, .... Top-level wrappers/helpers: `get_rsr128(void)`, `set_wsr128(__uint128_t c)`, `get_rsr(void)`, `get_rsrf(void)`, `get_rsrp(void)`, `get_rsr64(void)`, `get_rsrf64(void)`, `set_wsr32(int a)`, .... Important local data includes `a`, `b`.

## Control Flow
Execution is case-by-case through `get_rsr128`, `set_wsr128`, `get_rsr`, `get_rsrf`, `get_rsrp` and related wrappers; each function performs small setup, calls the target intrinsic or arithmetic idiom, and returns or stores the result for later inspection. Pragma-scoped target changes locally enable or disable architectural features for only part of the file, then restore the previous option state.

## Dependencies
Direct headers: `arm_acle.h`. Testsuite harness hooks: `dg-do`, `dg-options`, `dg-final`.

## Integration Points
The file integrates with GCC’s AArch64 frontend/backend via ACLE headers, target-feature flags, and DejaGnu postconditions that inspect diagnostics or generated assembly. `dg-final` checks make the emitted assembler or pattern shape part of the tested interface.

## Risks
Assembler-pattern checks are brittle against benign backend changes such as register allocation, scheduling, or mnemonic formatting differences. These tests are tightly coupled to exact architectural feature gating, so regressions may appear either as wrong code generation or as missing/incorrect predefined feature macros.

## Test/Build Signals
DejaGnu signals: `{ dg-do compile }`; `{ dg-options "-O1 -march=armv8-a" }`; `{ dg-final { check-function-bodies "**" "" } }`. The main build signal is successful compilation plus any follow-up directive-based scans for diagnostics or assembler text. Post-build validation relies on textual inspection of emitted code, so codegen shape is part of the expected outcome.
