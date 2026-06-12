# Research: sources/gcc/gcc/testsuite/gcc.target/arm/armv8_2-fp16-move-1.c

## Purpose
This file exercises ARM half-precision or bfloat16 support in `armv8_2-fp16-move-1.c`, either through ACLE intrinsics, register moves, or shared templates, and then checks the exact instructions GCC emits.

## Important APIs/Data Structures
- Function entry points under test: `test_load_1`, `test_load_2`, `test_store_1`, `test_store_2`, `test_load_store_1`, `test_load_store_2`, `test_select_1`, `test_select_2`, `test_select_3`, `test_select_4`, `test_select_5`, `test_select_6`....
- The important API layer is the ACLE scalar/vector intrinsic set and the specialized floating-point types; correctness is judged by the exact move, arithmetic, convert, or lane instruction emitted.
- Observed verification patterns include assembly/dump checks such as `vseleq\.f16\ts[0-9]+, s[0-9]+, s[0-9]+`, `vselgt\.f16\ts[0-9]+, s[0-9]+, s[0-9]+`, `vselge\.f16\ts[0-9]+, s[0-9]+, s[0-9]+`, `vmov\.f16`, `vcmp\.f16`, `vcmpe\.f16`....

## Control Flow
- Top-level functions defined here: `test_load_1`, `test_load_2`, `test_store_1`, `test_store_2`, `test_load_store_1`, `test_load_store_2`, `test_select_1`, `test_select_2`, `test_select_3`, `test_select_4`....
- Conditional branches are part of the test shape, typically to encourage predication, condition-code output materialization, or secure-state filtering.

## Dependencies
- Harness action: `dg-do compile`. This determines whether DejaGnu compiles, assembles, or otherwise processes the file.
- Target gating depends on effective-target checks such as `dg-require-effective-target arm_v8_2a_fp16_scalar_ok`.
- Backend behavior is pinned by options like `dg-options "-O2"`, `dg-add-options arm_v8_2a_fp16_scalar`, `dg-additional-options "-mfloat-abi=hard"`.
- Pass/fail ultimately depends on final scan directives, with 8 `dg-final` assertion(s) anchoring expected assembly or dump text.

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
- Key build knobs: `dg-options "-O2"`, `dg-add-options arm_v8_2a_fp16_scalar`, `dg-additional-options "-mfloat-abi=hard"`.
- The main success signals are textual scans for patterns like `vseleq\.f16\ts[0-9]+, s[0-9]+, s[0-9]+`, `vselgt\.f16\ts[0-9]+, s[0-9]+, s[0-9]+`, `vselge\.f16\ts[0-9]+, s[0-9]+, s[0-9]+`, `vmov\.f16`, `vcmp\.f16`, `vcmpe\.f16`, `vcmpe?\.f32`.
