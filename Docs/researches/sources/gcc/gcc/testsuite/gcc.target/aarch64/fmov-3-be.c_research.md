# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/fmov-3-be.c

## Purpose
This file is a floating-point instruction selection test in GCC's AArch64 testsuite. It drives a `compile` test with compiler options "-O2 -mbig-endian". Its success criterion is tied to assembler shape rather than program output.

## Important APIs/Data Structures
Compiler builtins: __builtin_shuffle Pragmas: GCC target ("arch=armv8-a") Key functions or function families: f_v4hi, f_v8hi, f_v4si, g_v4si, h_v4si, f_v4sf

## Control Flow
Control flow is intentionally shallow: 6 small function bodies are used as independent probes so GCC's optimizer cannot hide the code shape being checked. Observed structural cues in the source are return=6.

## Dependencies
DejaGNU directives used: do, final, options

## Integration Points
The file integrates with the testsuite validation layer through structured function-body matching.

## Risks
Regex-based assembler or dump matching can fail after legitimate scheduling, register-allocation, or comment-format changes even when semantics stay correct. Optimization level is part of the contract here; changing it can alter idiom recognition, inlining, and block layout enough to invalidate the expected pattern. The expected code shape is endianness-sensitive, which is why these tests pin an explicit endian mode.

## Test/Build Signals
`dg-do`: compile `dg-options`: "-O2 -mbig-endian" `dg-final` checks include check-function-bodies "**" "" "".
