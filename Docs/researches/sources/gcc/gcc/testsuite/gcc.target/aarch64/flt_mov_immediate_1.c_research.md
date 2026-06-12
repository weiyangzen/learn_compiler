# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/flt_mov_immediate_1.c

## Purpose
This file is a constant materialization test in GCC's AArch64 testsuite. It drives a `compile` test with compiler options "-O3". Its success criterion is tied to assembler shape rather than program output.

## Important APIs/Data Structures
Key functions or function families: f0, fn1, f1, f2, f3, f4

## Control Flow
Control flow is intentionally shallow: 6 small function bodies are used as independent probes so GCC's optimizer cannot hide the code shape being checked. Observed structural cues in the source are return=6.

## Dependencies
DejaGNU directives used: do, final, options

## Integration Points
The file integrates with the testsuite validation layer through structured function-body matching.

## Risks
Regex-based assembler or dump matching can fail after legitimate scheduling, register-allocation, or comment-format changes even when semantics stay correct. Optimization level is part of the contract here; changing it can alter idiom recognition, inlining, and block layout enough to invalidate the expected pattern.

## Test/Build Signals
`dg-do`: compile `dg-options`: "-O3" `dg-final` checks include check-function-bodies "**" "" "".
