# Research: sources/gcc/gcc/testsuite/gcc.target/arm/lob6.c

## Purpose
This file acts as a runtime regression or behavior check for Thumb code generation validated through post-build pattern matching.

## Important APIs/Data Structures
Direct includes: <stdlib.h>, "lob.h".
Defined functions/symbol entry points: check, main.
Externally referenced calls or builtin-like entry points: loop1, loop2, ref1, ref2, abort, reset_data.
Macro surface used by the test: TEST_CODE1, TEST_CODE2, MAYBE_LOB, MAYBE_LOB.
Notable target-specific mechanisms: abort-based failure path.

## Control Flow
Primary control flow is split across: `check`, `main`.
Loop constructs are present and are part of what the test is trying to preserve, optimize, or map onto target-specific instructions.
Conditional branches are explicit in the source, often to encourage a specific conditional instruction sequence, compare folding, or IT-block layout.
Runtime variants use `abort` as the failure sink; success is silent and returns normally from `main` or the checked helper.
Post-compilation validation is driven by dejagnu scans over assembly, function bodies, or ELF attributes rather than by verbose runtime logging.

## Dependencies
Harness directives in play: `dg-do` x1, `dg-require-effective-target` x1, `dg-skip-if` x1, `dg-options` x1, `dg-final` x2.
Source-level dependencies are limited to the direct includes listed above; several wrappers rely on shared `.x` fragments or local helper files for the actual test body.
The test is sensitive to target configuration: Thumb code generation.
Execution is gated by effective-target/skip rules, so the test only runs where the backend and multilib combination is meaningful.

## Integration Points
Integrates directly with GCC testsuite machinery: the source drives compilation and the dejagnu directives decide pass/fail from produced artifacts.

## Risks
Assembler/body regex checks are brittle: legitimate backend changes in register allocation, instruction spelling, scheduling, or canonicalization can require test updates even when behavior remains correct.
Runtime coverage is narrow and usually asserts only representative values or simple invariants; regressions outside those cases may go unnoticed.
Heavy skip logic can mask regressions on unsupported or misconfigured multilib combinations because the test simply does not execute there.

## Test/Build Signals
Primary harness action: `dg-do run`.
Build knobs are encoded directly in the source via: `dg-options "-march=armv8.1-m.main -mthumb -O3 --save-temps"`.
Target gating/selection: `dg-require-effective-target arm_v8_1m_lob_hw`; `dg-skip-if "avoid conflicting multilib options" { *-*-* } { "-marm" "-mcpu=*" }`.
Pass/fail is determined through instruction count checks, positive assembler scans.
There are 2 `dg-final` assertions in this file.
