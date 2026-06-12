# Research: sources/gcc/gcc/testsuite/gcc.target/arm/mtp_2.c

## Purpose
This file acts as a variant wrapper around a shared test fragment validated through post-build pattern matching.

## Important APIs/Data Structures
Direct includes: "mtp.c".

## Control Flow
After preprocessing, this file mainly contributes harness directives and a shared include. The executable behavior is supplied by the included fragment, while this wrapper selects options and expected output patterns.

## Dependencies
Harness directives in play: `dg-do` x1, `dg-require-effective-target` x2, `dg-options` x1, `dg-final` x1.
Source-level dependencies are limited to the direct includes listed above; several wrappers rely on shared `.x` fragments or local helper files for the actual test body.
Execution is gated by effective-target/skip rules, so the test only runs where the backend and multilib combination is meaningful.

## Integration Points
Integrates directly with GCC testsuite machinery: the source drives compilation and the dejagnu directives decide pass/fail from produced artifacts.

## Risks
Assembler/body regex checks are brittle: legitimate backend changes in register allocation, instruction spelling, scheduling, or canonicalization can require test updates even when behavior remains correct.

## Test/Build Signals
Primary harness action: `dg-do compile`.
Build knobs are encoded directly in the source via: `dg-options "-O -mtp=tpidrprw"`.
Target gating/selection: `dg-require-effective-target tls_native`; `dg-require-effective-target arm32`.
Pass/fail is determined through instruction count checks, positive assembler scans.
There are 1 `dg-final` assertions in this file.
