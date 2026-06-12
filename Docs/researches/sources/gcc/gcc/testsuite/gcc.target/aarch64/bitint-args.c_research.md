# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/bitint-args.c

## Purpose
This file is a AArch64 _BitInt ABI/layout regression test in GCC's AArch64 testsuite. It drives a `compile { target bitint` test with additional options "-std=c23 -O -fno-stack-clash-protection -g". Its success criterion is tied to assembler shape rather than program output.

## Important APIs/Data Structures
Preprocessor helpers: CHECK_ARG Key functions or function families: f2, f8, f9, f16, f19, f32, f42, f64, f65, f127, f128, f129

## Control Flow
Control flow is intentionally shallow: 12 small function bodies are used as independent probes so GCC's optimizer cannot hide the code shape being checked.

## Dependencies
DejaGNU directives used: additional-options, do, final

## Integration Points
The file integrates with the testsuite validation layer through structured function-body matching.

## Risks
Regex-based assembler or dump matching can fail after legitimate scheduling, register-allocation, or comment-format changes even when semantics stay correct. Optimization level is part of the contract here; changing it can alter idiom recognition, inlining, and block layout enough to invalidate the expected pattern.

## Test/Build Signals
`dg-do`: compile { target bitint `dg-additional-options`: "-std=c23 -O -fno-stack-clash-protection -g" `dg-final` checks include check-function-bodies "**" "".
