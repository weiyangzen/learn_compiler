# Research: sources/gcc/gcc/testsuite/gcc.target/arm/data-rel-2.c

## Purpose
This file acts as a targeted regression check validated through post-build pattern matching.

## Important APIs/Data Structures
Defined functions/symbol entry points: Foo.

## Control Flow
The main code path is concentrated in `Foo`, with the test observing how GCC lowers or executes that routine under the selected Arm configuration.
Post-compilation validation is driven by dejagnu scans over assembly, function bodies, or ELF attributes rather than by verbose runtime logging.

## Dependencies
Harness directives in play: `dg-skip-if` x2, `dg-options` x1, `dg-require-effective-target` x1, `dg-final` x3.
Execution is gated by effective-target/skip rules, so the test only runs where the backend and multilib combination is meaningful.

## Integration Points
Integrates directly with GCC testsuite machinery: the source drives compilation and the dejagnu directives decide pass/fail from produced artifacts.

## Risks
Assembler/body regex checks are brittle: legitimate backend changes in register allocation, instruction spelling, scheduling, or canonicalization can require test updates even when behavior remains correct.
Heavy skip logic can mask regressions on unsupported or misconfigured multilib combinations because the test simply does not execute there.

## Test/Build Signals
Build knobs are encoded directly in the source via: `dg-options "-fPIC -mno-pic-data-is-text-relative -mno-single-pic-base"`.
Target gating/selection: `dg-skip-if "Not supported in FDPIC" { arm*-*-uclinuxfdpiceabi } "*" ""`; `dg-skip-if "-mpure-code and -fPIC incompatible" { *-*-* } { "-mpure-code" }`; `dg-require-effective-target fpic`.
Pass/fail is determined through negative assembler scans, positive assembler scans.
There are 3 `dg-final` assertions in this file.
