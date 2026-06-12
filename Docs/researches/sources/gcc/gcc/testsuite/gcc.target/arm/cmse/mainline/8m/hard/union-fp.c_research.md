# Research: sources/gcc/gcc/testsuite/gcc.target/arm/cmse/mainline/8m/hard/union-fp.c

## Purpose
This file acts as a compile-time code-generation regression check for Arm CMSE / TrustZone-M, hard-float ABI, selected FPU feature set validated through post-build pattern matching.

## Important APIs/Data Structures
Defined functions/symbol entry points: fn_caller_0, fn_caller_1.
Externally referenced calls or builtin-like entry points: void, f_ptr.
Data-shape declarations include tagged aggregates union u_t_0, union u_t_1.
Notable target-specific mechanisms: cmse_nonsecure_call attribute.

## Control Flow
Primary control flow is split across: `fn_caller_0`, `fn_caller_1`.
Post-compilation validation is driven by dejagnu scans over assembly, function bodies, or ELF attributes rather than by verbose runtime logging.

## Dependencies
Harness directives in play: `dg-do` x1, `dg-options` x1, `dg-skip-if` x2, `dg-final` x1.
The test is sensitive to target configuration: Arm CMSE / TrustZone-M, hard-float ABI, selected FPU feature set.
Execution is gated by effective-target/skip rules, so the test only runs where the backend and multilib combination is meaningful.

## Integration Points
Exercises the Arm CMSE lowering path, especially how GCC emits secure gateway entry points, nonsecure call sequences, and register/FPU clearing around those boundaries.

## Risks
Assembler/body regex checks are brittle: legitimate backend changes in register allocation, instruction spelling, scheduling, or canonicalization can require test updates even when behavior remains correct.
Heavy skip logic can mask regressions on unsupported or misconfigured multilib combinations because the test simply does not execute there.

## Test/Build Signals
Primary harness action: `dg-do compile`.
Build knobs are encoded directly in the source via: `dg-options "-mcmse -mfloat-abi=hard -mfpu=fpv5-d16"`.
Target gating/selection: `dg-skip-if "Incompatible float ABI" { *-*-* } { "-mfloat-abi=*" } { "-mfloat-abi=hard" }`; `dg-skip-if "Skip these if testing single precision" {*-*-*} {"-mfpu=*-sp-*"} {""}`.
Pass/fail is determined through structured function-body regex checks.
There are 1 `dg-final` assertions in this file.
