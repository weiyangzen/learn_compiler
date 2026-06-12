# Research: sources/gcc/gcc/testsuite/gcc.target/i386/funcspec-2.c

## Purpose
This file exercises x86 function-specific options such as `__attribute__((target(...)))` or `#pragma GCC target` under compile. The immediate scenario is `Test whether using target specific options, we can generate FMA4 code.`, and the test keeps the source small so backend feature selection can be validated from diagnostics, runtime behavior, or final assembly.

## Important APIs/data structures
Locally defined routines: `flt_mul_add, dbl_mul_add, flt_mul_sub, dbl_mul_sub, flt_neg_mul_add, dbl_neg_mul_add, flt_neg_mul_sub, dbl_neg_mul_sub, main`. Notable macros or defines: `FMA4_ATTR`. Attributes that steer backend behavior: `__target__("fma4")`.

## Control flow
Execution enters `main`, which coordinates `flt_mul_add, dbl_mul_add, flt_mul_sub, dbl_mul_sub, flt_neg_mul_add, dbl_neg_mul_add, flt_neg_mul_sub, dbl_neg_mul_sub` and then reports success through process exit status or `abort()`-based assertions.

## Dependencies
Externally provided symbols or callbacks: `exit`. The DejaGnu harness also depends on target gating: `/* { dg-skip-if "" { *-*-* } { "-march=*" } { "-march=k8" } } */`.

## Integration points
The primary integration point is DejaGnu: directives select the target, compiler flags, and final pattern checks that connect this source file to GCC’s regression suite. The backend-facing contract is visible in the final scan clauses, which look for `vfmaddss, vfmaddsd, vfmsubss, vfmsubsd, vfnmaddss, vfnmaddsd, vfnmsubss, vfnmsubsd, and 8 more`. Compiler-option integration is explicit through `-O2 -march=k8`.

## Risks
Because the file is intentionally minimal, most maintenance risk sits in hidden assumptions: target feature availability, GCC-specific builtins or attributes, and DejaGnu scan patterns that can become stale as the backend evolves.

## Test/build signals
DejaGnu mode: `compile`. Build options: `-O2 -march=k8`. Target gating: `/* { dg-skip-if "" { *-*-* } { "-march=*" } { "-march=k8" } } */`. Final checks: `/* { dg-final { scan-assembler "vfmaddss" } } */, /* { dg-final { scan-assembler "vfmaddsd" } } */, /* { dg-final { scan-assembler "vfmsubss" } } */, /* { dg-final { scan-assembler "vfmsubsd" } } */, /* { dg-final { scan-assembler "vfnmaddss" } } */, /* { dg-final { scan-assembler "vfnmaddsd" } } */, and 10 more`.
