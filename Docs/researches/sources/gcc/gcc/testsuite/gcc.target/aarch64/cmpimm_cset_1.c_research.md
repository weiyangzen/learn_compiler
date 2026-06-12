# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/cmpimm_cset_1.c

## Purpose
This file is a compare/branch instruction selection test in GCC's AArch64 testsuite. It drives a `compile` test with compiler options "-save-temps -O2". Its success criterion is tied to assembler shape rather than program output.

## Important APIs/Data Structures
Key functions or function families: foo, fool

## Control Flow
Control flow is intentionally shallow: 2 small function bodies are used as independent probes so GCC's optimizer cannot hide the code shape being checked. Observed structural cues in the source are return=2.

## Dependencies
DejaGNU directives used: do, final, options

## Integration Points
The file integrates with the testsuite validation layer through assembler regex scans.

## Risks
Regex-based assembler or dump matching can fail after legitimate scheduling, register-allocation, or comment-format changes even when semantics stay correct. Optimization level is part of the contract here; changing it can alter idiom recognition, inlining, and block layout enough to invalidate the expected pattern.

## Test/Build Signals
`dg-do`: compile `dg-options`: "-save-temps -O2" `dg-final` checks include scan-assembler-not "cmp\tw\[0-9\]*.*", scan-assembler-not "cmp\tx\[0-9\]*.*", scan-assembler-times "sub\tw\[0-9\]+.*" 1, scan-assembler-times "sub\tx\[0-9\]+.*" 1, and 2 more.
