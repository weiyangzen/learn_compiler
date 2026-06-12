# Research: sources/gcc/gcc/testsuite/gcc.target/arm/armv8_1m-fp16-move-1.c

## Purpose
This file exercises ARM half-precision or bfloat16 support in `armv8_1m-fp16-move-1.c`, either through ACLE intrinsics, register moves, or shared templates, and then checks the exact instructions GCC emits.

## Important APIs/Data Structures
- Function entry points under test: `r_w`, `w_r`, `w_w`, `r_m_m128`, `r_m_m127`, `r_m_m1`, `r_m_0`, `r_m_1`, `r_m_255`, `r_m_256`, `w_m_m128`, `w_m_m127`....
- The important API layer is the ACLE scalar/vector intrinsic set and the specialized floating-point types; correctness is judged by the exact move, arithmetic, convert, or lane instruction emitted.

## Control Flow
- Top-level functions defined here: `r_w`, `w_r`, `w_w`, `r_m_m128`, `r_m_m127`, `r_m_m1`, `r_m_0`, `r_m_1`, `r_m_255`, `r_m_256`....

## Dependencies
- Harness action: `dg-do compile`. This determines whether DejaGnu compiles, assembles, or otherwise processes the file.
- Target gating depends on effective-target checks such as `dg-require-effective-target arm_v8_1m_mve_ok`.
- Backend behavior is pinned by options like `dg-options "-O -mfp16-format=ieee"`, `dg-add-options arm_v8_1m_mve`, `dg-additional-options "-mfloat-abi=hard"`.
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
- Primary build mode: `dg-do compile`.
- Key build knobs: `dg-options "-O -mfp16-format=ieee"`, `dg-add-options arm_v8_1m_mve`, `dg-additional-options "-mfloat-abi=hard"`.
- With few or no explicit scan patterns, the build signal is mostly successful compilation/assembly of the declared test functions under the requested target feature set.
