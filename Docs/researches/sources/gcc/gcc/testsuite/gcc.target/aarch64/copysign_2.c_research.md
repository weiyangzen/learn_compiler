# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/copysign_2.c

## Purpose
This file is a floating-point sign-manipulation codegen test in GCC's AArch64 testsuite. It drives a `run` test with compiler options "-O2 --save-temps". Its success criterion is tied to assembler shape rather than program output. A small runtime path is present so the test can reject wrong-code with `abort()` instead of relying only on pattern matching.

## Important APIs/Data Structures
Compiler builtins: __builtin_abort, __builtin_copysignf Key functions or function families: check, check1, check2, check3, check4, check5, main

## Control Flow
Control flow is intentionally shallow and localized so the backend transformation under test stays easy for the dg harness to observe. Observed structural cues in the source are if=6, return=6. Where runtime checking is used, the success path falls through and any mismatch terminates with `abort()`.

## Dependencies
DejaGNU directives used: do, final, options

## Integration Points
The file integrates with the testsuite validation layer through assembler regex scans.

## Risks
Regex-based assembler or dump matching can fail after legitimate scheduling, register-allocation, or comment-format changes even when semantics stay correct. Optimization level is part of the contract here; changing it can alter idiom recognition, inlining, and block layout enough to invalidate the expected pattern.

## Test/Build Signals
`dg-do`: run `dg-options`: "-O2 --save-temps" `dg-final` checks include scan-assembler-not "copysign\tw".
