# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/f16_mov_immediate_1.c

## Purpose
This file is a constant materialization test in GCC's AArch64 testsuite. It drives a `compile` test with compiler options "-O3"; effective-target gates arm_v8_2a_fp16_scalar_ok. Its success criterion is tied to assembler shape rather than program output.

## Important APIs/Data Structures
Key functions or function families: f1, f2, f3, f4, f5

## Control Flow
Control flow is intentionally shallow: 5 small function bodies are used as independent probes so GCC's optimizer cannot hide the code shape being checked. Observed structural cues in the source are return=2.

## Dependencies
DejaGNU directives used: add-options, do, final, options, require-effective-target

## Integration Points
The file integrates with the testsuite validation layer through assembler regex scans.

## Risks
Regex-based assembler or dump matching can fail after legitimate scheduling, register-allocation, or comment-format changes even when semantics stay correct. Optimization level is part of the contract here; changing it can alter idiom recognition, inlining, and block layout enough to invalidate the expected pattern.

## Test/Build Signals
`dg-do`: compile `dg-options`: "-O3" `dg-require-effective-target`: arm_v8_2a_fp16_scalar_ok `dg-final` checks include scan-assembler-times {fmov\th[0-9]+, #?1\.7e\+1, scan-assembler-times {fmov\th[0-9]+, #?-1\.0e\+0, scan-assembler-times {fmov\th[0-9]+, #?1\.6e\+1.
