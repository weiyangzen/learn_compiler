# Research: sources/gcc/gcc/testsuite/gcc.target/arm/flip-thumb.c

## Purpose
This file acts as a compile-time code-generation regression check validated through post-build pattern matching.

## Important APIs/Data Structures
Defined functions/symbol entry points: foo, bar.

## Control Flow
Primary control flow is split across: `foo`, `bar`.
Post-compilation validation is driven by dejagnu scans over assembly, function bodies, or ELF attributes rather than by verbose runtime logging.

## Dependencies
Harness directives in play: `dg-do` x1, `dg-skip-if` x2, `dg-options` x1, `dg-final` x3.
Execution is gated by effective-target/skip rules, so the test only runs where the backend and multilib combination is meaningful.

## Integration Points
Integrates directly with GCC testsuite machinery: the source drives compilation and the dejagnu directives decide pass/fail from produced artifacts.

## Risks
Assembler/body regex checks are brittle: legitimate backend changes in register allocation, instruction spelling, scheduling, or canonicalization can require test updates even when behavior remains correct.
Heavy skip logic can mask regressions on unsupported or misconfigured multilib combinations because the test simply does not execute there.

## Test/Build Signals
Primary harness action: `dg-do compile`.
Build knobs are encoded directly in the source via: `dg-options "-O2 -mflip-thumb -mno-restrict-it"`.
Target gating/selection: `dg-skip-if "" { ! { arm_thumb1_ok || arm_thumb2_ok } }`; `dg-skip-if "" arm_cortex_m`.
Pass/fail is determined through instruction count checks, positive assembler scans.
There are 3 `dg-final` assertions in this file.
