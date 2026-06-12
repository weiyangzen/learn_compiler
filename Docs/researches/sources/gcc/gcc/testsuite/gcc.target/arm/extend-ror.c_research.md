# Research: sources/gcc/gcc/testsuite/gcc.target/arm/extend-ror.c

## Purpose
This file acts as a compile-time code-generation regression check validated through post-build pattern matching.

## Important APIs/Data Structures
Defined functions/symbol entry points: zeroextractsi2_8_8, zeroextractsi2_8_16, signextractsi2_8_8, signextractsi2_8_16, zeroextractsi2_16_8, signextractsi2_16_8.

## Control Flow
Primary control flow is split across: `zeroextractsi2_8_8`, `zeroextractsi2_8_16`, `signextractsi2_8_8`, `signextractsi2_8_16`, `zeroextractsi2_16_8`, `signextractsi2_16_8`.
Post-compilation validation is driven by dejagnu scans over assembly, function bodies, or ELF attributes rather than by verbose runtime logging.

## Dependencies
Harness directives in play: `dg-do` x1, `dg-skip-if` x1, `dg-require-effective-target` x1, `dg-add-options` x1, `dg-additional-options` x1, `dg-final` x2.
Execution is gated by effective-target/skip rules, so the test only runs where the backend and multilib combination is meaningful.

## Integration Points
Integrates directly with GCC testsuite machinery: the source drives compilation and the dejagnu directives decide pass/fail from produced artifacts.

## Risks
Assembler/body regex checks are brittle: legitimate backend changes in register allocation, instruction spelling, scheduling, or canonicalization can require test updates even when behavior remains correct.
Heavy skip logic can mask regressions on unsupported or misconfigured multilib combinations because the test simply does not execute there.

## Test/Build Signals
Primary harness action: `dg-do compile`.
Build knobs are encoded directly in the source via: `dg-add-options arm_arch_v6`; `dg-additional-options "-O -marm"`.
Target gating/selection: `dg-skip-if "avoid conflicting multilib options" { *-*-* } { "-march=*" } { "-march=armv6" }`; `dg-require-effective-target arm_arm_ok`.
Pass/fail is determined through instruction count checks, positive assembler scans.
There are 2 `dg-final` assertions in this file.
