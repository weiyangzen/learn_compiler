# Research: sources/gcc/gcc/testsuite/gcc.target/arm/cmse/mainline/8m/softfp-sp/cmse-8.c

## Purpose
This file acts as a variant wrapper around a shared test fragment for Arm CMSE / TrustZone-M, softfp ABI, soft-float ABI, selected FPU feature set validated through post-build pattern matching.

## Important APIs/Data Structures
Direct includes: "../../../cmse-8.x".
Notable target-specific mechanisms: cmse_nonsecure_call attribute.

## Control Flow
After preprocessing, this file mainly contributes harness directives and a shared include. The executable behavior is supplied by the included fragment, while this wrapper selects options and expected output patterns.

## Dependencies
Harness directives in play: `dg-do` x1, `dg-options` x1, `dg-skip-if` x2, `dg-final` x7.
Source-level dependencies are limited to the direct includes listed above; several wrappers rely on shared `.x` fragments or local helper files for the actual test body.
The test is sensitive to target configuration: Arm CMSE / TrustZone-M, softfp ABI, soft-float ABI, selected FPU feature set.
Execution is gated by effective-target/skip rules, so the test only runs where the backend and multilib combination is meaningful.

## Integration Points
Exercises the Arm CMSE lowering path, especially how GCC emits secure gateway entry points, nonsecure call sequences, and register/FPU clearing around those boundaries.

## Risks
Much of the semantic body may live in a shared include file, so reading this wrapper alone can hide the exact data flow or edge cases being instantiated.
Assembler/body regex checks are brittle: legitimate backend changes in register allocation, instruction spelling, scheduling, or canonicalization can require test updates even when behavior remains correct.
Heavy skip logic can mask regressions on unsupported or misconfigured multilib combinations because the test simply does not execute there.

## Test/Build Signals
Primary harness action: `dg-do compile`.
Build knobs are encoded directly in the source via: `dg-options "-mcmse -mfloat-abi=softfp -mfpu=fpv5-sp-d16"`.
Target gating/selection: `dg-skip-if "Incompatible float ABI" { *-*-* } { "-mfloat-abi=*" } { "-mfloat-abi=softfp" }`; `dg-skip-if "Skip these if testing double precision" {*-*-*} {"-mfpu=fpv[4-5]-d16"} {""}`.
Pass/fail is determined through negative assembler scans, positive assembler scans.
There are 7 `dg-final` assertions in this file.
