# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/bti-3.c

## Purpose
This file is a branch protection / BTI regression test in GCC's AArch64 testsuite. It drives a `run` test with compiler options "--save-temps -mbranch-protection=standard"; effective-target gates lp64, aarch64_bti_hw. Its success criterion is tied to assembler shape rather than program output. A small runtime path is present so the test can reject wrong-code with `abort()` instead of relying only on pattern matching.

## Important APIs/Data Structures
Key functions or function families: baz, g, f, main

## Control Flow
Control flow is intentionally shallow: 4 small function bodies are used as independent probes so GCC's optimizer cannot hide the code shape being checked. Observed structural cues in the source are if=4, return=4. Where runtime checking is used, the success path falls through and any mismatch terminates with `abort()`.

## Dependencies
Direct includes: setjmp.h DejaGNU directives used: do, final, options, require-effective-target

## Integration Points
The file integrates with the testsuite validation layer through assembler regex scans.

## Risks
Regex-based assembler or dump matching can fail after legitimate scheduling, register-allocation, or comment-format changes even when semantics stay correct. ABI-adjacent builtins and varargs paths are historically fragile because small calling-convention changes can surface as backend regressions.

## Test/Build Signals
`dg-do`: run `dg-options`: "--save-temps -mbranch-protection=standard" `dg-require-effective-target`: lp64, aarch64_bti_hw `dg-final` checks include scan-assembler "hint\t36".
