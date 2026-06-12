# Research: sources/gcc/gcc/testsuite/gcc.target/arm/mve/intrinsics/vld2q_f32.c

## Purpose
This GCC Arm MVE testsuite file is a compile-time regression for `vld2q_f32`, `vld2q`. It checks lowering on `/* { dg-require-effective-target arm_v8_1m_mve_fp_ok } */` and expects the generated assembly to match `vld20.32`, `vld21.32`. The build is driven with `/* { dg-add-options arm_v8_1m_mve_fp } */`, `/* { dg-additional-options "-O2" } */` and relies on DejaGnu assembler/body matching instead of runtime execution. The file also pairs typed intrinsics with overloaded aliases to confirm both spellings reach the same backend pattern.

## Important APIs/data structures
- Intrinsics or helper calls exercised: `vld2q_f32`, `vld2q`.
- Wrapper functions: `foo(float32_t const *addr) -> float32x4x2_t`, `foo1(float32_t const *addr) -> float32x4x2_t`.
- MVE or scalar types appearing in the test surface: `float32_t`, `float32x4x2_t`.
- Expected assembly markers from the body comments: `vld20.32`, `vld21.32`.

## Control flow
The file is straight-line code only: each top-level function is a leaf wrapper intended to compile into one specific MVE instruction pattern or a fixed short sequence.
- `foo` returns `return vld2q_f32 (addr);` directly.
- `foo1` returns `return vld2q (addr);` directly.

## Dependencies
- Header dependency: `"arm_mve.h"`.
- Architecture gate: `/* { dg-require-effective-target arm_v8_1m_mve_fp_ok } */`.
- Compiler option hooks: `/* { dg-add-options arm_v8_1m_mve_fp } */`, `/* { dg-additional-options "-O2" } */`.
- C++ compatibility guard: `extern "C"` keeps symbol names stable when the test is compiled as C++.

## Integration points
- The file plugs into GCC's `gcc.target/arm/mve/intrinsics` testsuite, so DejaGnu compiles it as a backend code-generation check.
- It exercises `arm_mve.h` ACLE entry points and verifies that the front end selects the intended MVE builtin form for the listed wrapper functions.
- Typed intrinsics and overloaded aliases are both present, which ties this test to GCC's overload resolution and builtin alias plumbing.
- Assembler comment patterns are anchored on `vld20.32`, `vld21.32`, so the test also integrates with the `check-function-bodies` pattern matcher.

## Risks
- The test is sensitive to exact instruction spelling and scheduling because `check-function-bodies` matches regexes against emitted assembly.
- Structure load/store tests rely on tuple register ordering, so alternative register allocation or load/store splitting could invalidate the expected patterns.
- Floating-point MVE tests additionally depend on FP-enabled target selection and stable NaN/min-max lowering rules.

## Test/build signals
- dg-require-effective-target: `/* { dg-require-effective-target arm_v8_1m_mve_fp_ok } */`.
- dg-add-options: `/* { dg-add-options arm_v8_1m_mve_fp } */`.
- dg-additional-options: `/* { dg-additional-options "-O2" } */`.
- dg-final: `/* { dg-final { check-function-bodies "**" "" } } */`, `/* { dg-final { scan-assembler-not "__ARM_undef" } } */`.
- Wrapper count: `2` top-level test function(s).
- There is no runtime harness in the file; success is defined by clean compilation plus the final assembler scans.
