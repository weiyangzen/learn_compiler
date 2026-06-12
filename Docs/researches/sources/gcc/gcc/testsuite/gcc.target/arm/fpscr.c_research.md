# Research: sources/gcc/gcc/testsuite/gcc.target/arm/fpscr.c

## Purpose
This file acts as a compile-time code-generation regression check for soft-float ABI validated through post-build pattern matching.

## Important APIs/Data Structures
Defined functions/symbol entry points: test_fpscr.
Externally referenced calls or builtin-like entry points: __builtin_arm_set_fpscr, __builtin_arm_get_fpscr.
Compiler/runtime builtins or ABI hooks touched here: __builtin_arm_set_fpscr, __builtin_arm_get_fpscr.

## Control Flow
The main code path is concentrated in `test_fpscr`, with the test observing how GCC lowers or executes that routine under the selected Arm configuration.
Post-compilation validation is driven by dejagnu scans over assembly, function bodies, or ELF attributes rather than by verbose runtime logging.

## Dependencies
Harness directives in play: `dg-do` x1, `dg-require-effective-target` x1, `dg-skip-if` x1, `dg-add-options` x1, `dg-final` x2.
The test is sensitive to target configuration: soft-float ABI.
Execution is gated by effective-target/skip rules, so the test only runs where the backend and multilib combination is meaningful.

## Integration Points
Integrates directly with GCC testsuite machinery: the source drives compilation and the dejagnu directives decide pass/fail from produced artifacts.

## Risks
Assembler/body regex checks are brittle: legitimate backend changes in register allocation, instruction spelling, scheduling, or canonicalization can require test updates even when behavior remains correct.
Heavy skip logic can mask regressions on unsupported or misconfigured multilib combinations because the test simply does not execute there.

## Test/Build Signals
Primary harness action: `dg-do compile`.
Build knobs are encoded directly in the source via: `dg-add-options arm_fp`.
Target gating/selection: `dg-require-effective-target arm_fp_ok`; `dg-skip-if "need fp instructions" { *-*-* } { "-mfloat-abi=soft" } { "" }`.
Pass/fail is determined through instruction count checks, positive assembler scans.
There are 2 `dg-final` assertions in this file.
