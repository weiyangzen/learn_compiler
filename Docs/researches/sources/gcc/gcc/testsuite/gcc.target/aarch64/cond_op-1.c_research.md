# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/cond_op-1.c

## Purpose
This file is a conditional-select instruction selection test in GCC's AArch64 testsuite. It drives a `compile` test with compiler options "-O2". Its success criterion is tied to assembler shape rather than program output.

## Important APIs/Data Structures
Key functions or function families: full, fuu, fllll

## Control Flow
Control flow is intentionally shallow: 3 small function bodies are used as independent probes so GCC's optimizer cannot hide the code shape being checked. Observed structural cues in the source are return=3.

## Dependencies
DejaGNU directives used: do, final, options

## Integration Points
The file integrates with the testsuite validation layer through assembler regex scans.

## Risks
Regex-based assembler or dump matching can fail after legitimate scheduling, register-allocation, or comment-format changes even when semantics stay correct. Optimization level is part of the contract here; changing it can alter idiom recognition, inlining, and block layout enough to invalidate the expected pattern.

## Test/Build Signals
`dg-do`: compile `dg-options`: "-O2" `dg-final` checks include scan-assembler-times "csinv\tw\[0-9\]*" 2, scan-assembler-times "csinv\tx\[0-9\]*" 1.
