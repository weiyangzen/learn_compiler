# Research: sources/gcc/gcc/testsuite/gcc.target/arm/fma.c

## Purpose
This file acts as a variant wrapper around a shared test fragment for Thumb code generation, hard-float ABI, selected FPU feature set validated through post-build pattern matching.

## Important APIs/Data Structures
Direct includes: "fma.h".

## Control Flow
After preprocessing, this file mainly contributes harness directives and a shared include. The executable behavior is supplied by the included fragment, while this wrapper selects options and expected output patterns.

## Dependencies
Harness directives in play: `dg-do` x1, `dg-skip-if` x4, `dg-options` x1, `dg-final` x8.
Source-level dependencies are limited to the direct includes listed above; several wrappers rely on shared `.x` fragments or local helper files for the actual test body.
The test is sensitive to target configuration: Thumb code generation, hard-float ABI, selected FPU feature set.
Execution is gated by effective-target/skip rules, so the test only runs where the backend and multilib combination is meaningful.

## Integration Points
Integrates directly with GCC testsuite machinery: the source drives compilation and the dejagnu directives decide pass/fail from produced artifacts.

## Risks
Assembler/body regex checks are brittle: legitimate backend changes in register allocation, instruction spelling, scheduling, or canonicalization can require test updates even when behavior remains correct.
Heavy skip logic can mask regressions on unsupported or misconfigured multilib combinations because the test simply does not execute there.

## Test/Build Signals
Primary harness action: `dg-do compile`.
Build knobs are encoded directly in the source via: `dg-options "-O2 -mcpu=cortex-a15 -mfpu=vfpv4 -mfloat-abi=hard"`.
Target gating/selection: `dg-skip-if "avoid conflicts with multilib options" { ! arm_thumb2_ok } { "-mthumb" } { "" }`; `dg-skip-if "avoid conflicts with multilib options" { *-*-* } { "-mcpu=*" } { "-mcpu=cortex-a15" }`; `dg-skip-if "avoid conflicts with multilib options" { *-*-* } { "-mfpu=*" } { "-mfpu=vfpv4" }`; `dg-skip-if "avoid conflicts with multilib options" { *-*-* } { "-mfloat-abi=*" } { "-mfloat-abi=hard" }`.
Pass/fail is determined through instruction count checks, positive assembler scans.
There are 8 `dg-final` assertions in this file.
