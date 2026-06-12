# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/ccmp_5.c

## Purpose
This file is a compare/branch instruction selection test in GCC's AArch64 testsuite. It drives a `compile` test with compiler options "-O2". Its success criterion is tied to assembler shape rather than program output.

## Important APIs/Data Structures
Key functions or function families: f1, f2

## Control Flow
Control flow is intentionally shallow: 2 small function bodies are used as independent probes so GCC's optimizer cannot hide the code shape being checked.

## Dependencies
DejaGNU directives used: final, options

## Integration Points
The file integrates with the testsuite validation layer through assembler regex scans.

## Risks
Regex-based assembler or dump matching can fail after legitimate scheduling, register-allocation, or comment-format changes even when semantics stay correct. Optimization level is part of the contract here; changing it can alter idiom recognition, inlining, and block layout enough to invalidate the expected pattern.

## Test/Build Signals
`dg-options`: "-O2" `dg-final` checks include scan-assembler-times "\tccmp\t" 2, scan-assembler-times "\tcset\t" 2, scan-assembler-times "\tcmp\t" 2, scan-assembler-not "\torr\t".
