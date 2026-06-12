# Research: sources/gcc/gcc/testsuite/gcc.target/arm/bf16_dup.c

## Purpose
This file exercises ARM half-precision or bfloat16 support in `bf16_dup.c`, either through ACLE intrinsics, register moves, or shared templates, and then checks the exact instructions GCC emits.

## Important APIs/Data Structures
- Function entry points under test: `test_vbfdot_vcreate`, `test_vcombine_bf16`, `test_vget_high_bf16`, `test_vget_low_bf16`, `test_vget_lane_bf16`, `test_vgetq_lane_bf16`, `test_vset_lane_bf16`, `test_vsetq_lane_bf16`, `vdup_test`, `vdupq_test`, `test_vdup_lane_bf16`, `test_vdupq_lane_bf16`....
- Key data structures/types referenced directly: `bfloat16_t`.
- Headers/templates pulled in by the file: `"arm_neon.h"`.
- The important API layer is the ACLE scalar/vector intrinsic set and the specialized floating-point types; correctness is judged by the exact move, arithmetic, convert, or lane instruction emitted.
- Observed verification patterns include assembly/dump checks such as `vdot.bf16\td[0-9]+, d[0-9]+, d[0-9]+`, `vdup\.16\td[0-9]+, r[0-9]+`, `vdup\.16\tq[0-9]+, r[0-9]+`, `vdup\.16\td[0-9]+, d[0-9]+\[1\]`, `vdup\.16\tq[0-9]+, d[0-9]+\[1\]`.

## Control Flow
- Top-level functions defined here: `test_vbfdot_vcreate`, `test_vcombine_bf16`, `test_vget_high_bf16`, `test_vget_low_bf16`, `test_vget_lane_bf16`, `test_vgetq_lane_bf16`, `test_vset_lane_bf16`, `test_vsetq_lane_bf16`, `vdup_test`, `vdupq_test`....

## Dependencies
- Harness action: `dg-do assemble { target { arm*-*-*`. This determines whether DejaGnu compiles, assembles, or otherwise processes the file.
- Target gating depends on effective-target checks such as `dg-require-effective-target arm_v8_2a_bf16_neon_ok`.
- Backend behavior is pinned by options like `dg-add-options arm_v8_2a_bf16_neon`, `dg-additional-options "-save-temps -march=armv8.2-a+bf16+fp16"`.
- Source-level dependencies are limited and explicit: `"arm_neon.h"`. The test relies on those headers/templates being available but does not define a wider subsystem dependency graph locally.
- Pass/fail ultimately depends on final scan directives, with 5 `dg-final` assertion(s) anchoring expected assembly or dump text.

## Integration Points
- The file integrates with GCC's DejaGnu testsuite rather than with production runtime code; its observable output is compiler diagnostics, assembly text, or RTL dump content.
- Its main downstream integration point is the ARM backend: instruction selection, attribute handling, calling convention details, and feature gating all surface through this test.
- For FP16/BF16 cases, the bridge is the ACLE intrinsic/type headers plus ARM feature enablement flags; the file verifies that front-end types and back-end instruction selection stay aligned.

## Risks
- Assembly-pattern tests are brittle by design: harmless mnemonic spelling changes, different register allocation, or alternative but equivalent lowering can break the scan without a real semantic regression.
- Optimization level is part of the contract. Any backend or middle-end change that alters if-conversion, vectorization, inlining, or scheduling can invalidate expected output.
- Half/bfloat tests are especially exposed to target-feature mismatches and header intrinsic changes, because a missing feature bit can silently change overload availability or force a different instruction form.

## Test/Build Signals
- Primary build mode: `dg-do assemble { target { arm*-*-*`.
- Key build knobs: `dg-add-options arm_v8_2a_bf16_neon`, `dg-additional-options "-save-temps -march=armv8.2-a+bf16+fp16"`.
- The main success signals are textual scans for patterns like `vdot.bf16\td[0-9]+, d[0-9]+, d[0-9]+`, `vdup\.16\td[0-9]+, r[0-9]+`, `vdup\.16\tq[0-9]+, r[0-9]+`, `vdup\.16\td[0-9]+, d[0-9]+\[1\]`, `vdup\.16\tq[0-9]+, d[0-9]+\[1\]`.
