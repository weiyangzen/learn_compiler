# Research: sources/gcc/gcc/testsuite/gcc.target/arm/fixed_float_conversion.c

## Purpose
This file acts as a compile-time code-generation regression check for soft-float ABI validated through post-build pattern matching.

## Important APIs/Data Structures
Defined functions/symbol entry points: fixed_to_float, float_to_fixed.

## Control Flow
Primary control flow is split across: `fixed_to_float`, `float_to_fixed`.
Post-compilation validation is driven by dejagnu scans over assembly, function bodies, or ELF attributes rather than by verbose runtime logging.

## Dependencies
Harness directives in play: `dg-do` x1, `dg-require-effective-target` x1, `dg-options` x1, `dg-add-options` x1, `dg-skip-if` x1, `dg-final` x2.
The test is sensitive to target configuration: soft-float ABI.
Execution is gated by effective-target/skip rules, so the test only runs where the backend and multilib combination is meaningful.

## Integration Points
Integrates directly with GCC testsuite machinery: the source drives compilation and the dejagnu directives decide pass/fail from produced artifacts.

## Risks
Assembler/body regex checks are brittle: legitimate backend changes in register allocation, instruction spelling, scheduling, or canonicalization can require test updates even when behavior remains correct.
Heavy skip logic can mask regressions on unsupported or misconfigured multilib combinations because the test simply does not execute there.

## Test/Build Signals
Primary harness action: `dg-do compile`.
Build knobs are encoded directly in the source via: `dg-options "-O1"`; `dg-add-options arm_vfp3`.
Target gating/selection: `dg-require-effective-target arm_vfp3_ok`; `dg-skip-if "need fp instructions" { *-*-* } { "-mfloat-abi=soft" } { "" }`.
Pass/fail is determined through positive assembler scans.
There are 2 `dg-final` assertions in this file.
