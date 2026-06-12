# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/fmov-5-le.c

## Purpose
This file is a floating-point instruction selection test in GCC's AArch64 testsuite. It drives a `compile` test with compiler options "-O2 -mlittle-endian". Its success criterion is tied to assembler shape rather than program output.

## Important APIs/Data Structures
Compiler builtins: __builtin_shuffle Pragmas: GCC target ("arch=armv8.2-a+fp16") Key functions or function families: f_v4hf, g_v4hf, h_v4hf, f_v8hf, g_v8hf, h_v8hf, f_v4bf, g_v4bf, h_v4bf, f_v8bf, g_v8bf, h_v8bf

## Control Flow
Control flow is intentionally shallow: 12 small function bodies are used as independent probes so GCC's optimizer cannot hide the code shape being checked. Observed structural cues in the source are return=12.

## Dependencies
DejaGNU directives used: do, final, options

## Integration Points
The file integrates with the testsuite validation layer through structured function-body matching.

## Risks
Regex-based assembler or dump matching can fail after legitimate scheduling, register-allocation, or comment-format changes even when semantics stay correct. Optimization level is part of the contract here; changing it can alter idiom recognition, inlining, and block layout enough to invalidate the expected pattern. The expected code shape is endianness-sensitive, which is why these tests pin an explicit endian mode.

## Test/Build Signals
`dg-do`: compile `dg-options`: "-O2 -mlittle-endian" `dg-final` checks include check-function-bodies "**" "" "".
