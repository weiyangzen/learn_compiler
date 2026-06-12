# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/copysign_4.c

## Purpose
This file is a floating-point sign-manipulation codegen test in GCC's AArch64 testsuite. It drives a `compile` test with compiler options "-O2 -march=armv8-a+sve". Its success criterion is tied to assembler shape rather than program output.

## Important APIs/Data Structures
Compiler builtins: __builtin_copysign, __builtin_copysignf Key functions or function families: f1, f2

## Control Flow
Control flow is intentionally shallow: 2 small function bodies are used as independent probes so GCC's optimizer cannot hide the code shape being checked. Observed structural cues in the source are return=2.

## Dependencies
DejaGNU directives used: do, final, options

## Integration Points
The file integrates with the testsuite validation layer through assembler regex scans.

## Risks
Regex-based assembler or dump matching can fail after legitimate scheduling, register-allocation, or comment-format changes even when semantics stay correct. Optimization level is part of the contract here; changing it can alter idiom recognition, inlining, and block layout enough to invalidate the expected pattern.

## Test/Build Signals
`dg-do`: compile `dg-options`: "-O2 -march=armv8-a+sve" `dg-final` checks include scan-assembler-times "movi\t" 1, scan-assembler-times "mov\tz" 1, scan-assembler-not "copysign\tw", scan-assembler-not "dup\tw".
