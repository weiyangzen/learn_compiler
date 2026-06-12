# Research: sources/gcc/gcc/testsuite/gcc.target/arm/f16_f64_conv_no_dp.c

## Purpose
This file acts as a compile-time code-generation regression check for hard-float ABI, soft-float ABI, selected FPU feature set.

## Important APIs/Data Structures
Defined functions/symbol entry points: foo, bar.
Notable target-specific mechanisms: half-precision storage/type.

## Control Flow
Primary control flow is split across: `foo`, `bar`.

## Dependencies
Harness directives in play: `dg-do` x1, `dg-require-effective-target` x1, `dg-skip-if` x3, `dg-options` x1.
The test is sensitive to target configuration: hard-float ABI, soft-float ABI, selected FPU feature set.
Execution is gated by effective-target/skip rules, so the test only runs where the backend and multilib combination is meaningful.

## Integration Points
Integrates directly with GCC testsuite machinery: the source drives compilation and the dejagnu directives decide pass/fail from produced artifacts.

## Risks
Heavy skip logic can mask regressions on unsupported or misconfigured multilib combinations because the test simply does not execute there.

## Test/Build Signals
Primary harness action: `dg-do compile`.
Build knobs are encoded directly in the source via: `dg-options "-O1 -mfpu=fpv5-sp-d16 -mfloat-abi=hard -mfp16-format=ieee"`.
Target gating/selection: `dg-require-effective-target arm_fp16_ok`; `dg-skip-if "do not override fpu" { *-*-* } { "-mfpu=*" } { "-mfpu=fpv5-sp-d16" }`; `dg-skip-if "do not disable fpu" { *-*-* } { "-mfloat-abi=soft" } { * }`; `dg-skip-if "do not override fp16-format" { *-*-* } { "-mfp16-format=*" } { "-mfp16-format=ieee" }`.
