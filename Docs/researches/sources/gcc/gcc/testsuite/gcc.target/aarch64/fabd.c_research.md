# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/fabd.c

## Purpose
This file is a floating-point instruction selection test in GCC's AArch64 testsuite. It drives a `run` test with compiler options "-O1 -fno-inline --save-temps". Its success criterion is tied to assembler shape rather than program output. A small runtime path is present so the test can reject wrong-code with `abort()` instead of relying only on pattern matching.

## Important APIs/Data Structures
Key functions or function families: fabd_d, fabd_f, main

## Control Flow
Control flow is intentionally shallow: 3 small function bodies are used as independent probes so GCC's optimizer cannot hide the code shape being checked. Observed structural cues in the source are if=2, return=1. Where runtime checking is used, the success path falls through and any mismatch terminates with `abort()`.

## Dependencies
DejaGNU directives used: do, final, options

## Integration Points
The file integrates with the testsuite validation layer through assembler regex scans.

## Risks
Regex-based assembler or dump matching can fail after legitimate scheduling, register-allocation, or comment-format changes even when semantics stay correct. Optimization level is part of the contract here; changing it can alter idiom recognition, inlining, and block layout enough to invalidate the expected pattern.

## Test/Build Signals
`dg-do`: run `dg-options`: "-O1 -fno-inline --save-temps" `dg-final` checks include scan-assembler "fabd\td\[0-9\]+", scan-assembler "fabd\ts\[0-9\]+".
