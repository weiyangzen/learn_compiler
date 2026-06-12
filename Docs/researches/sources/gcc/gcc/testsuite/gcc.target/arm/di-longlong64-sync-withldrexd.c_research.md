# Research: sources/gcc/gcc/testsuite/gcc.target/arm/di-longlong64-sync-withldrexd.c

## Purpose
This file acts as a variant wrapper around a shared test fragment validated through post-build pattern matching.

## Important APIs/Data Structures
Direct includes: "../../gcc.dg/di-longlong64-sync-1.c".

## Control Flow
After preprocessing, this file mainly contributes harness directives and a shared include. The executable behavior is supplied by the included fragment, while this wrapper selects options and expected output patterns.

## Dependencies
Harness directives in play: `dg-do` x1, `dg-options` x1, `dg-require-effective-target` x1, `dg-add-options` x1, `dg-message` x3, `dg-final` x5.
Source-level dependencies are limited to the direct includes listed above; several wrappers rely on shared `.x` fragments or local helper files for the actual test body.
Execution is gated by effective-target/skip rules, so the test only runs where the backend and multilib combination is meaningful.

## Integration Points
Integrates directly with GCC testsuite machinery: the source drives compilation and the dejagnu directives decide pass/fail from produced artifacts.

## Risks
Much of the semantic body may live in a shared include file, so reading this wrapper alone can hide the exact data flow or edge cases being instantiated.
Assembler/body regex checks are brittle: legitimate backend changes in register allocation, instruction spelling, scheduling, or canonicalization can require test updates even when behavior remains correct.

## Test/Build Signals
Primary harness action: `dg-do compile`.
Build knobs are encoded directly in the source via: `dg-options "-marm -std=gnu99"`; `dg-add-options arm_arch_v6k`.
Target gating/selection: `dg-require-effective-target arm_arch_v6k_arm_ok`.
Pass/fail is determined through negative assembler scans, instruction count checks, positive assembler scans.
There are 5 `dg-final` assertions in this file.
