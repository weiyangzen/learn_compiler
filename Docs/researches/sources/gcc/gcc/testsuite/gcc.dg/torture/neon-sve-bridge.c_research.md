# Research: sources/gcc/gcc/testsuite/gcc.dg/torture/neon-sve-bridge.c

## Purpose
This file is an Arm NEON/SVE code-generation and runtime bridge test in GCC's `gcc.dg/torture` testsuite. It is exercised in `unspecified` mode. It exercises the bridge intrinsics that move 128-bit lanes between NEON and SVE vectors and aborts on any mismatch.

## Important APIs/data structures
Defined entrypoints/helpers: svget_neonq_test, svset_neonq_test, svdup_neonq_test, main. Important called APIs: abort, svdupq_n_s64, svget_neonq_s64, vgetq_lane_s64, vsetq_lane_s64, svset_neonq_s64, svlasta_s64, svptrue_b64, svlastb_s64, svptrue_pat_b8.

## Control flow
The main definitions are svget_neonq_test, svset_neonq_test, svdup_neonq_test, main. `main` acts as the test harness entrypoint. The test uses conditional checks to distinguish correct and regressed code generation paths. Failures are reported by calling `abort` or `__builtin_abort`, which makes the test self-checking under `dg-do run`.

## Dependencies
Direct includes: <arm_neon_sve_bridge.h>. External symbols or helpers: void abort (void).

## Integration points
The file plugs into the GCC DejaGnu testsuite through `dg-*` directives embedded in comments.

## Risks
The main risk is that a small-looking testcase may depend on exact optimizer, ABI, or instruction-selection details that are easy to perturb during refactoring.

## Test/build signals
The main build signal is simply whether the testcase compiles or runs successfully under the torture harness.
