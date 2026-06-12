# Research: sources/gcc/gcc/testsuite/gcc.target/arm/armv8_2-fp16-neon-2.c

## Purpose
This file exercises ARM half-precision or bfloat16 support in `armv8_2-fp16-neon-2.c`, either through ACLE intrinsics, register moves, or shared templates, and then checks the exact instructions GCC emits.

## Important APIs/Data Structures
- Function entry points under test: `VCMP1_TEST`, `VCVT_TEST`, `UNOP_TEST`, `BINOP_TEST`, `VCMP2_TEST`, `BINOP_N_TEST`, `test_vpmax_16x4`, `test_vpmin_16x4`, `TERNOP_TEST`, `test_vmov_n_f16`, `test_vdup_n_f16`, `test_vmovq_n_f16`....
- Important local macros: `MSTRCAT`, `UNOP_TEST`, `BINOP_TEST`, `BINOP_LANE_TEST`, `BINOP_LANEQ_TEST`, `BINOP_N_TEST`, `TERNOP_TEST`, `VCMP1_TEST`, `VCMP2_TEST`, `VCVT_TEST`, `VCVT_N_TEST`. These usually generate repetitive intrinsic wrappers or large inline-asm payloads.
- Key data structures/types referenced directly: `float16x4_t`, `float16x8_t`, `float16_t`, `uint16x4_t`, `uint16x8_t`.
- Headers/templates pulled in by the file: `<arm_neon.h>`.
- The important API layer is the ACLE scalar/vector intrinsic set and the specialized floating-point types; correctness is judged by the exact move, arithmetic, convert, or lane instruction emitted.
- Observed verification patterns include assembly/dump checks such as `vceq\.f16\td[0-9]+, d[0-9]+, #0`, `vceq\.f16\tq[0-9]+, q[0-9]+, #0`, `vcgt\.f16\td[0-9]+, d[0-9]+, #0`, `vcgt\.f16\tq[0-9]+, q[0-9]+, #0`, `vcge\.f16\td[0-9]+, d[0-9]+, #0`, `vcge\.f16\tq[0-9]+, q[0-9]+, #0`....

## Control Flow
- Top-level functions defined here: `VCMP1_TEST`, `VCVT_TEST`, `UNOP_TEST`, `BINOP_TEST`, `VCMP2_TEST`, `BINOP_N_TEST`, `test_vpmax_16x4`, `test_vpmin_16x4`, `TERNOP_TEST`, `test_vmov_n_f16`....
- Macro invocations such as `VCMP1_TEST(vceqz)`, `VCMP1_TEST(vcgtz)`, `VCMP1_TEST(vcgez)`, `VCMP1_TEST(vcltz)`, `VCMP1_TEST(vclez)`, `VCVT_TEST(vcvt, _f16_s16, float, int)`... expand into multiple related test functions without hand-writing each case.

## Dependencies
- Harness action: `dg-do compile`. This determines whether DejaGnu compiles, assembles, or otherwise processes the file.
- Target gating depends on effective-target checks such as `dg-require-effective-target arm_v8_2a_fp16_neon_ok`.
- Backend behavior is pinned by options like `dg-options "-O2 -ffast-math"`, `dg-add-options arm_v8_2a_fp16_neon`.
- Source-level dependencies are limited and explicit: `<arm_neon.h>`. The test relies on those headers/templates being available but does not define a wider subsystem dependency graph locally.
- Pass/fail ultimately depends on final scan directives, with 124 `dg-final` assertion(s) anchoring expected assembly or dump text.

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
- Key build knobs: `dg-options "-O2 -ffast-math"`, `dg-add-options arm_v8_2a_fp16_neon`.
- The main success signals are textual scans for patterns like `vceq\.f16\td[0-9]+, d[0-9]+, #0`, `vceq\.f16\tq[0-9]+, q[0-9]+, #0`, `vcgt\.f16\td[0-9]+, d[0-9]+, #0`, `vcgt\.f16\tq[0-9]+, q[0-9]+, #0`, `vcge\.f16\td[0-9]+, d[0-9]+, #0`, `vcge\.f16\tq[0-9]+, q[0-9]+, #0`, `vclt.f16\td[0-9]+, d[0-9]+, #0`, `vclt.f16\tq[0-9]+, q[0-9]+, #0`....
