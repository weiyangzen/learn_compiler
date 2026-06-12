# Research: sources/gcc/gcc/testsuite/gcc.target/arm/armv8_2-fp16-scalar-1.c

## Purpose
This file exercises ARM half-precision or bfloat16 support in `armv8_2-fp16-scalar-1.c`, either through ACLE intrinsics, register moves, or shared templates, and then checks the exact instructions GCC emits.

## Important APIs/Data Structures
- Function entry points under test: `test_vcvth_f16_s32`, `test_vcvth_n_f16_s32`, `test_vcvth_f16_u32`, `test_vcvth_n_f16_u32`, `test_vcvth_u32_f16`, `test_vcvth_n_u32_f16`, `test_vcvth_s32_f16`, `test_vcvth_n_s32_f16`, `test_vcvtah_s32_f16`, `test_vcvtah_u32_f16`, `test_vcvtmh_s32_f16`, `test_vcvtmh_u32_f16`....
- Important local macros: `MSTRCAT`, `UNOP_TEST`, `BINOP_TEST`, `TERNOP_TEST`. These usually generate repetitive intrinsic wrappers or large inline-asm payloads.
- Key data structures/types referenced directly: `float16_t`.
- Headers/templates pulled in by the file: `<arm_fp16.h>`.
- The important API layer is the ACLE scalar/vector intrinsic set and the specialized floating-point types; correctness is judged by the exact move, arithmetic, convert, or lane instruction emitted.
- Observed verification patterns include assembly/dump checks such as `vcvt\.f16\.s32\ts[0-9]+, s[0-9]+`, `vcvt\.f16\.s32\ts[0-9]+, s[0-9]+, #1`, `vcvt\.f16\.u32\ts[0-9]+, s[0-9]+`, `vcvt\.f16\.u32\ts[0-9]+, s[0-9]+, #1`, `vcvt\.u32\.f16\ts[0-9]+, s[0-9]+`, `vcvt\.u32\.f16\ts[0-9]+, s[0-9]+, #1`....

## Control Flow
- Top-level functions defined here: `test_vcvth_f16_s32`, `test_vcvth_n_f16_s32`, `test_vcvth_f16_u32`, `test_vcvth_n_f16_u32`, `test_vcvth_u32_f16`, `test_vcvth_n_u32_f16`, `test_vcvth_s32_f16`, `test_vcvth_n_s32_f16`, `test_vcvtah_s32_f16`, `test_vcvtah_u32_f16`....
- Macro invocations such as `UNOP_TEST(vabs)`, `UNOP_TEST(vneg)`, `UNOP_TEST(vrnd)`, `UNOP_TEST(vrndi)`, `UNOP_TEST(vrnda)`, `UNOP_TEST(vrndm)`... expand into multiple related test functions without hand-writing each case.

## Dependencies
- Harness action: `dg-do compile`. This determines whether DejaGnu compiles, assembles, or otherwise processes the file.
- Target gating depends on effective-target checks such as `dg-require-effective-target arm_v8_2a_fp16_scalar_ok`.
- Backend behavior is pinned by options like `dg-options "-O2"`, `dg-add-options arm_v8_2a_fp16_scalar`.
- Source-level dependencies are limited and explicit: `<arm_fp16.h>`. The test relies on those headers/templates being available but does not define a wider subsystem dependency graph locally.
- Pass/fail ultimately depends on final scan directives, with 34 `dg-final` assertion(s) anchoring expected assembly or dump text.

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
- Key build knobs: `dg-options "-O2"`, `dg-add-options arm_v8_2a_fp16_scalar`.
- The main success signals are textual scans for patterns like `vcvt\.f16\.s32\ts[0-9]+, s[0-9]+`, `vcvt\.f16\.s32\ts[0-9]+, s[0-9]+, #1`, `vcvt\.f16\.u32\ts[0-9]+, s[0-9]+`, `vcvt\.f16\.u32\ts[0-9]+, s[0-9]+, #1`, `vcvt\.u32\.f16\ts[0-9]+, s[0-9]+`, `vcvt\.u32\.f16\ts[0-9]+, s[0-9]+, #1`, `vcvt\.s32\.f16\ts[0-9]+, s[0-9]+`, `vcvt\.s32\.f16\ts[0-9]+, s[0-9]+, #1`....
