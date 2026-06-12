# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/fminnm_1.c

## Purpose
This file is a floating-point instruction selection test in GCC's AArch64 testsuite. It drives a `compile` test with compiler options "-O2 -ftree-vectorize -fno-vect-cost-model". Its success criterion is tied to assembler shape rather than program output.

## Important APIs/Data Structures
Compiler builtins: __builtin_fmin, __builtin_fminf Pragmas: GCC target "+nosve" Key functions or function families: f1, f2

## Control Flow
Control flow is intentionally shallow: 2 small function bodies are used as independent probes so GCC's optimizer cannot hide the code shape being checked. Observed structural cues in the source are for=2, return=2.

## Dependencies
DejaGNU directives used: final, options

## Integration Points
The file integrates with the testsuite validation layer through assembler regex scans.

## Risks
Regex-based assembler or dump matching can fail after legitimate scheduling, register-allocation, or comment-format changes even when semantics stay correct. Optimization level is part of the contract here; changing it can alter idiom recognition, inlining, and block layout enough to invalidate the expected pattern.

## Test/Build Signals
`dg-options`: "-O2 -ftree-vectorize -fno-vect-cost-model" `dg-final` checks include scan-assembler-times {\tfminnm\tv[0-9]+\.4s, v[0-9]+\.4s, v[0-9]+\.4s\n, scan-assembler-times {\tfminnmv\ts[0-9]+, v[0-9]+\.4s\n, scan-assembler-times {\tfminnm\tv[0-9]+\.2d, v[0-9]+\.2d, v[0-9]+\.2d\n, scan-assembler-times {\tfminnmp\td[0-9]+, v[0-9]+\.2d\n.
