# Research: sources/gcc/gcc/testsuite/gcc.target/arm/mve/intrinsics/vldrdq_gather_base_wb_z_s64.c

## Purpose
This GCC Arm MVE testsuite file is a compile-time regression for `vldrdq_gather_base_wb_z_s64`. It checks lowering on `/* { dg-require-effective-target arm_v8_1m_mve_ok } */` and expects the generated assembly to match `vmsr`, `vpst`, `vldrdt.u64`. The build is driven with `/* { dg-add-options arm_v8_1m_mve } */`, `/* { dg-additional-options "-O2" } */` and relies on DejaGnu assembler/body matching instead of runtime execution.

## Important APIs/data structures
- Intrinsics or helper calls exercised: `vldrdq_gather_base_wb_z_s64`.
- Wrapper functions: `foo(uint64x2_t *addr, mve_pred16_t p) -> int64x2_t`.
- MVE or scalar types appearing in the test surface: `mve_pred16_t`, `int64x2_t`, `uint64x2_t`.
- Expected assembly markers from the body comments: `vmsr`, `vpst`, `vldrdt.u64`.

## Control flow
The file is straight-line code only: each top-level function is a leaf wrapper intended to compile into one specific MVE instruction pattern or a fixed short sequence.
- `foo` returns `return vldrdq_gather_base_wb_z_s64 (addr, 0, p);` directly.

## Dependencies
- Header dependency: `"arm_mve.h"`.
- Architecture gate: `/* { dg-require-effective-target arm_v8_1m_mve_ok } */`.
- Compiler option hooks: `/* { dg-add-options arm_v8_1m_mve } */`, `/* { dg-additional-options "-O2" } */`.
- C++ compatibility guard: `extern "C"` keeps symbol names stable when the test is compiled as C++.

## Integration points
- The file plugs into GCC's `gcc.target/arm/mve/intrinsics` testsuite, so DejaGnu compiles it as a backend code-generation check.
- It exercises `arm_mve.h` ACLE entry points and verifies that the front end selects the intended MVE builtin form for the listed wrapper functions.
- Assembler comment patterns are anchored on `vmsr`, `vpst`, `vldrdt.u64`, so the test also integrates with the `check-function-bodies` pattern matcher.

## Risks
- The test is sensitive to exact instruction spelling and scheduling because `check-function-bodies` matches regexes against emitted assembly.
- Predicated variants depend on stable predicate setup and tail-predicated instruction selection; backend changes can break the regex without changing semantics.
- Addressing-mode tests are vulnerable to legal but different base-update or offset-materialization strategies in the Arm backend.

## Test/build signals
- dg-require-effective-target: `/* { dg-require-effective-target arm_v8_1m_mve_ok } */`.
- dg-add-options: `/* { dg-add-options arm_v8_1m_mve } */`.
- dg-additional-options: `/* { dg-additional-options "-O2" } */`.
- dg-final: `/* { dg-final { check-function-bodies "**" "" } } */`, `/* { dg-final { scan-assembler-not "__ARM_undef" } } */`.
- Wrapper count: `1` top-level test function(s).
- There is no runtime harness in the file; success is defined by clean compilation plus the final assembler scans.
