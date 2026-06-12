# Research: sources/gcc/gcc/testsuite/gcc.target/arm/mve/intrinsics/vminnmavq_p_f32.c

## Purpose
This GCC Arm MVE testsuite file is a compile-time regression for `vminnmavq_p_f32`, `vminnmavq_p`. It checks lowering on `/* { dg-require-effective-target arm_v8_1m_mve_fp_ok } */` and expects the generated assembly to match `vmsr`, `vpst`, `vminnmavt.f32`. The build is driven with `/* { dg-add-options arm_v8_1m_mve_fp } */`, `/* { dg-additional-options "-O2" } */` and relies on DejaGnu assembler/body matching instead of runtime execution. The file also pairs typed intrinsics with overloaded aliases to confirm both spellings reach the same backend pattern.

## Important APIs/data structures
- Intrinsics or helper calls exercised: `vminnmavq_p_f32`, `vminnmavq_p`.
- Wrapper functions: `foo(float32_t a, float32x4_t b, mve_pred16_t p) -> float32_t`, `foo1(float32_t a, float32x4_t b, mve_pred16_t p) -> float32_t`, `foo2(float32x4_t b, mve_pred16_t p) -> float32_t`.
- MVE or scalar types appearing in the test surface: `mve_pred16_t`, `float32_t`, `float32x4_t`.
- Expected assembly markers from the body comments: `vmsr`, `vpst`, `vminnmavt.f32`.

## Control flow
The file is straight-line code only: each top-level function is a leaf wrapper intended to compile into one specific MVE instruction pattern or a fixed short sequence.
- `foo` returns `return vminnmavq_p_f32 (a, b, p);` directly.
- `foo1` returns `return vminnmavq_p (a, b, p);` directly.
- `foo2` returns `return vminnmavq_p (1.1, b, p);` directly.

## Dependencies
- Header dependency: `"arm_mve.h"`.
- Architecture gate: `/* { dg-require-effective-target arm_v8_1m_mve_fp_ok } */`.
- Compiler option hooks: `/* { dg-add-options arm_v8_1m_mve_fp } */`, `/* { dg-additional-options "-O2" } */`.
- C++ compatibility guard: `extern "C"` keeps symbol names stable when the test is compiled as C++.

## Integration points
- The file plugs into GCC's `gcc.target/arm/mve/intrinsics` testsuite, so DejaGnu compiles it as a backend code-generation check.
- It exercises `arm_mve.h` ACLE entry points and verifies that the front end selects the intended MVE builtin form for the listed wrapper functions.
- Typed intrinsics and overloaded aliases are both present, which ties this test to GCC's overload resolution and builtin alias plumbing.
- Assembler comment patterns are anchored on `vmsr`, `vpst`, `vminnmavt.f32`, so the test also integrates with the `check-function-bodies` pattern matcher.

## Risks
- The test is sensitive to exact instruction spelling and scheduling because `check-function-bodies` matches regexes against emitted assembly.
- Predicated variants depend on stable predicate setup and tail-predicated instruction selection; backend changes can break the regex without changing semantics.
- Floating-point MVE tests additionally depend on FP-enabled target selection and stable NaN/min-max lowering rules.

## Test/build signals
- dg-require-effective-target: `/* { dg-require-effective-target arm_v8_1m_mve_fp_ok } */`.
- dg-add-options: `/* { dg-add-options arm_v8_1m_mve_fp } */`.
- dg-additional-options: `/* { dg-additional-options "-O2" } */`.
- dg-final: `/* { dg-final { check-function-bodies "**" "" } } */`, `/* { dg-final { scan-assembler-not "__ARM_undef" } } */`.
- Wrapper count: `3` top-level test function(s).
- There is no runtime harness in the file; success is defined by clean compilation plus the final assembler scans.
