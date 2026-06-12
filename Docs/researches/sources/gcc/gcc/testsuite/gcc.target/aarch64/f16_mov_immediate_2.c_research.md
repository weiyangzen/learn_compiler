# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/f16_mov_immediate_2.c

## Purpose
This file is a constant materialization test in GCC's AArch64 testsuite. It drives a `compile` test with compiler options "-O3"; effective-target gates arm_v8_2a_fp16_scalar_ok. Its success criterion is tied to assembler shape rather than program output.

## Important APIs/Data Structures
Key functions or function families: f0, fn1, f1, f2, f3

## Control Flow
Control flow is intentionally shallow: 5 small function bodies are used as independent probes so GCC's optimizer cannot hide the code shape being checked. Observed structural cues in the source are return=5.

## Dependencies
Direct includes: arm_fp16.h DejaGNU directives used: add-options, do, final, options, require-effective-target

## Integration Points
The file integrates with the testsuite validation layer through assembler regex scans.

## Risks
Regex-based assembler or dump matching can fail after legitimate scheduling, register-allocation, or comment-format changes even when semantics stay correct. Optimization level is part of the contract here; changing it can alter idiom recognition, inlining, and block layout enough to invalidate the expected pattern.

## Test/Build Signals
`dg-do`: compile `dg-options`: "-O3" `dg-require-effective-target`: arm_v8_2a_fp16_scalar_ok `dg-final` checks include scan-assembler-times "movi\tv\[0-9\]+\\\.4h, ?#0" 1, scan-assembler-times "movi\tv\[0-9\]+\\\.4h, 0x80, lsl 8" 1, scan-assembler-times "movi\tv\[0-9\]+\\\.4h, 0x5c, lsl 8" 1, scan-assembler-times "movi\tv\[0-9\]+\\\.4h, 0x7c, lsl 8" 1, and 1 more.
