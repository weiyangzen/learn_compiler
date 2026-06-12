# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/advsimd-intrinsics/vst3q_lane_f16_indices_1.c

## Purpose
Provides a compile-only negative test for lane-index validation on structured store intrinsics. Each file intentionally invokes one intrinsic with too-large and negative lane constants so GCC must emit the expected range diagnostic. Top intent comments: none. Declared `dg-do` modes: compile.

## Important APIs/data structures
Functions or generated entry points visible in this file: f_vst3q_lane_f16, vst3q_lane_f16.

## Control flow
Control flow is intentionally trivial: one helper function calls the target intrinsic twice with invalid compile-time lane constants and then returns. Visible structured control in this file includes 1 explicit `return` path(s).

## Dependencies
Direct includes: <arm_neon.h>. Required effective targets: arm_neon_fp16_ok { target { arm*-*-* } }. Extra compiler or target options: none. Local include fragments named by this file: none. Cross-file dependencies that are also part of this work item: none. Most runtime tests additionally depend on the GCC DejaGnu harness and on helper macros from `arm-neon-ref.h` / `compute-ref-data.h` for vector declarations, loads, result buffers, and comparison routines.

## Integration points
The file integrates with the GCC testsuite through DejaGnu directives, target feature gates, and the standard AdvSIMD helper headers. Its key integration point is the front-end diagnostic path: the intrinsic headers must reject the invalid lane constant at compile time. Skip or xfail conditions visible here: { dg-skip-if "" { *-*-* } { "-fno-fat-lto-objects" } }. `dg-final` assertions visible here: none.

## Risks
The negative lane tests depend on exact diagnostic wording and range text emitted by the intrinsic headers, which is sensitive to frontend refactors.

## Test/build signals
Primary harness mode: compile. Effective-target gates: arm_neon_fp16_ok { target { arm*-*-* } }. Extra build flags: none. The file contains 0 `dg-final` checks, 0 expected warning directives, and 2 expected error directives. Success is a compile-only pass that emits the expected `dg-error` diagnostics for both out-of-range lane constants.
