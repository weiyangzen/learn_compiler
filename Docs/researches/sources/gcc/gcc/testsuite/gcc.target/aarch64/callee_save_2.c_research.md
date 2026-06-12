# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/callee_save_2.c

## Purpose
This file is a callee-save register allocation test in GCC's AArch64 testsuite. It drives a `compile` test with compiler options "-O2 -fomit-frame-pointer". Its success criterion is tied to assembler shape rather than program output.

## Important APIs/Data Structures
Key functions or function families: foo

## Control Flow
Control flow is intentionally shallow: 1 small function bodies are used as independent probes so GCC's optimizer cannot hide the code shape being checked. Observed structural cues in the source are return=1.

## Dependencies
DejaGNU directives used: final, options

## Integration Points
The file integrates with the testsuite validation layer through assembler regex scans.

## Risks
Regex-based assembler or dump matching can fail after legitimate scheduling, register-allocation, or comment-format changes even when semantics stay correct. Optimization level is part of the contract here; changing it can alter idiom recognition, inlining, and block layout enough to invalidate the expected pattern.

## Test/Build Signals
`dg-options`: "-O2 -fomit-frame-pointer" `dg-final` checks include scan-assembler {\tstp\tx30, x19, \[sp,, scan-assembler {\tldp\tx30, x19, \[sp\],, scan-assembler {\tstr\tw1, \[sp,, scan-assembler {\tldr\tw0, \[sp,.
