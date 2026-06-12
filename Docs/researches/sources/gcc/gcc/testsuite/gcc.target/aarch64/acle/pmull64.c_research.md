# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/acle/pmull64.c

## Purpose
Validates AArch64 ACLE/code-generation coverage for `vgetq_lane_s32, vreinterpretq_s32_p128, vmull_p64`, usually by compiling small wrappers and checking emitted instructions, feature macros, or expected diagnostics.

## Important APIs/Data Structures
Primary intrinsic surface: `vgetq_lane_s32`, `vreinterpretq_s32_p128`, `vmull_p64`. Top-level wrappers/helpers: `foo(poly64_t a, poly64_t b)`.

## Control Flow
Execution is case-by-case through `foo`; each function performs small setup, calls the target intrinsic or arithmetic idiom, and returns or stores the result for later inspection. Pragma-scoped target changes locally enable or disable architectural features for only part of the file, then restore the previous option state.

## Dependencies
Direct headers: `arm_neon.h`. Testsuite harness hooks: `dg-do`, `dg-additional-options`, `dg-final`.

## Integration Points
The file integrates with GCC’s AArch64 frontend/backend via ACLE headers, target-feature flags, and DejaGnu postconditions that inspect diagnostics or generated assembly. `dg-final` checks make the emitted assembler or pattern shape part of the tested interface.

## Risks
Assembler-pattern checks are brittle against benign backend changes such as register allocation, scheduling, or mnemonic formatting differences. Lane-oriented cases are susceptible to off-by-one errors and architecture-specific constraints on which lane indices are legal.

## Test/Build Signals
DejaGnu signals: `{ dg-do compile }`; `{ dg-additional-options "-march=armv8.2-a" }`; `{ dg-final { scan-assembler "\tpmull\tv" } }`. The main build signal is successful compilation plus any follow-up directive-based scans for diagnostics or assembler text. Post-build validation relies on textual inspection of emitted code, so codegen shape is part of the expected outcome.
