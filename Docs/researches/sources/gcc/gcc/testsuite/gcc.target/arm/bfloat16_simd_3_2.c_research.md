# Research: sources/gcc/gcc/testsuite/gcc.target/arm/bfloat16_simd_3_2.c

## Purpose
This file exercises ARM half-precision or bfloat16 support in `bfloat16_simd_3_2.c`, either through ACLE intrinsics, register moves, or shared templates, and then checks the exact instructions GCC emits.

## Important APIs/Data Structures
- Function entry points under test: `stacktest1`, `stacktest2`, `stacktest3`, `stacktest4`, `stacktest5`, `stacktest6`, `stacktest7`, `stacktest8`, `c2`.
- Key data structures/types referenced directly: `bfloat16_t`.
- Headers/templates pulled in by the file: `<arm_neon.h>`.
- The important API layer is the ACLE scalar/vector intrinsic set and the specialized floating-point types; correctness is judged by the exact move, arithmetic, convert, or lane instruction emitted.

## Control Flow
- Top-level functions defined here: `stacktest1`, `stacktest2`, `stacktest3`, `stacktest4`, `stacktest5`, `stacktest6`, `stacktest7`, `stacktest8`, `c2`.

## Dependencies
- Harness action: `dg-do assemble { target { arm*-*-*`. This determines whether DejaGnu compiles, assembles, or otherwise processes the file.
- Target gating depends on effective-target checks such as `dg-require-effective-target arm_softfp_ok`, `dg-require-effective-target arm_v8_neon_ok`, `dg-require-effective-target arm_v8_2a_bf16_neon_ok`.
- Backend behavior is pinned by options like `dg-additional-options "-mcpu=unset -march=armv8.2-a -mfloat-abi=softfp -mfpu=neon-fp-armv8"`, `dg-additional-options "-O3 --save-temps -std=gnu90"`.
- Source-level dependencies are limited and explicit: `<arm_neon.h>`. The test relies on those headers/templates being available but does not define a wider subsystem dependency graph locally.
- Pass/fail ultimately depends on final scan directives, with 1 `dg-final` assertion(s) anchoring expected assembly or dump text.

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
- Key build knobs: `dg-additional-options "-mcpu=unset -march=armv8.2-a -mfloat-abi=softfp -mfpu=neon-fp-armv8"`, `dg-additional-options "-O3 --save-temps -std=gnu90"`.
- With few or no explicit scan patterns, the build signal is mostly successful compilation/assembly of the declared test functions under the requested target feature set.
