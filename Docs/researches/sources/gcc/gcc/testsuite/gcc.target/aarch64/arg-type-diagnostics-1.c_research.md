# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/arg-type-diagnostics-1.c

## Purpose
This negative ACLE test verifies that an intrinsic requiring a constant immediate rejects a runtime variable. It specifically uses `vrsra_n_s32` with a non-constant shift argument and expects the front end to complain.

## Important APIs/Data Structures
Important items are `int32x2_t`, `vcreate_s32`, and `vrsra_n_s32` from `arm_neon.h`, plus the explanatory comment about why the `dg-error` line number is set to `0`. Headers/templates referenced: `"arm_neon.h"`. Locally visible functions: `foo`. Notable builtin/intrinsic calls: `vcreate_s32`; `vrsra_n_s32`.

## Control Flow
`foo` creates two vectors, calls `vrsra_n_s32(arg1, arg2, a)` with the variable `a`, and returns the result variable. The file passes only if the intrinsic expander rejects the non-constant immediate and emits the targeted diagnostic.

## Dependencies
Dependency is limited to `arm_neon.h` and the AArch64 target selection in `dg-do`. There is no runtime harness. Local integration files named by this source: `arm_neon.h`. DejaGnu target filters make the test architecture-sensitive.

## Integration Points
It integrates with GCC's immediate-operand validation for AArch64 intrinsics and with DejaGnu's diagnostic matching.

## Risks
The test is brittle to wording or line-number format changes in the emitted diagnostic.

## Test/Build Signals
Execution mode: `/* { dg-do compile { target { aarch64*-*-* } } } */`. Target/options gates: `/* { dg-options "-O2" } */`. Expected diagnostics: `/* { dg-error "must be a constant immediate" "" { target *-*-* } 0 } */`.
