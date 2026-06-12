# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/const_create_using_fmov.c

## Purpose
This file is a floating-point instruction selection test in GCC's AArch64 testsuite. It drives a `compile` test with additional options "-march=armv9-a -Ofast". Its success criterion is tied to assembler shape rather than program output.

## Important APIs/Data Structures
Key functions or function families: g, h, f1, f2, f3, f4, fn4, f5, f6

## Control Flow
Control flow is intentionally shallow: 9 small function bodies are used as independent probes so GCC's optimizer cannot hide the code shape being checked. Observed structural cues in the source are return=9.

## Dependencies
Direct includes: arm_neon.h DejaGNU directives used: additional-options, do, final

## Integration Points
The file integrates with the testsuite validation layer through structured function-body matching. It also exercises the target intrinsic headers, so frontend type checking and backend lowering are both in play.

## Risks
Regex-based assembler or dump matching can fail after legitimate scheduling, register-allocation, or comment-format changes even when semantics stay correct. Optimization level is part of the contract here; changing it can alter idiom recognition, inlining, and block layout enough to invalidate the expected pattern.

## Test/Build Signals
`dg-do`: compile `dg-additional-options`: "-march=armv9-a -Ofast" `dg-final` checks include check-function-bodies "**" "" "".
