# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/ccmp_1.c

## Purpose
This file is a compare/branch instruction selection test in GCC's AArch64 testsuite. It drives a `compile` test with compiler options "-O2 -ffinite-math-only". Its success criterion is tied to assembler shape rather than program output.

## Important APIs/Data Structures
Key functions or function families: f1, f2, f3, f4, f5, f6, f7, f8, f9, f10, f11, f12, and 1 more

## Control Flow
Control flow is intentionally shallow: 13 small function bodies are used as independent probes so GCC's optimizer cannot hide the code shape being checked. Observed structural cues in the source are return=13.

## Dependencies
DejaGNU directives used: do, final, options

## Integration Points
The file integrates with the testsuite validation layer through assembler regex scans.

## Risks
Regex-based assembler or dump matching can fail after legitimate scheduling, register-allocation, or comment-format changes even when semantics stay correct. Optimization level is part of the contract here; changing it can alter idiom recognition, inlining, and block layout enough to invalidate the expected pattern.

## Test/Build Signals
`dg-do`: compile `dg-options`: "-O2 -ffinite-math-only" `dg-final` checks include scan-assembler "cmp\t(.)+32", scan-assembler "cmp\t(.)+33", scan-assembler "cmp\t(.)+34", scan-assembler "cmp\t(.)+35", and 7 more.
