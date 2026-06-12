# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/fmul_lane_1.c

## Purpose
This file is a floating-point instruction selection test in GCC's AArch64 testsuite. It drives a `compile` test with compiler options "-O". Its success criterion is tied to assembler shape rather than program output.

## Important APIs/Data Structures
Pragmas: GCC target "+simd+fp16" Key functions or function families: f1, f2, f3, f4, f5, f6, f7, f8

## Control Flow
Control flow is intentionally shallow: 8 small function bodies are used as independent probes so GCC's optimizer cannot hide the code shape being checked. Observed structural cues in the source are return=8.

## Dependencies
DejaGNU directives used: final, options

## Integration Points
The file integrates with the testsuite validation layer through assembler regex scans.

## Risks
Regex-based assembler or dump matching can fail after legitimate scheduling, register-allocation, or comment-format changes even when semantics stay correct. Optimization level is part of the contract here; changing it can alter idiom recognition, inlining, and block layout enough to invalidate the expected pattern.

## Test/Build Signals
`dg-options`: "-O" `dg-final` checks include scan-assembler-times {\tfmul\tv0.4h, v0.4h, v1.h\[0\], scan-assembler-times {\tfmul\tv0.4h, v0.4h, v1.h\[3\], scan-assembler-times {\tfmul\tv0.4h, v0.4h, v1.h\[7\], scan-assembler-times {\tfmul\tv0.8h, v0.8h, v1.h\[0\], and 2 more.
