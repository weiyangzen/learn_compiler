# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/fmls.c

## Purpose
This file is a floating-point instruction selection test in GCC's AArch64 testsuite. It drives a `compile` test with compiler options "-O3". Its success criterion is tied to assembler shape rather than program output.

## Important APIs/Data Structures
Preprocessor helpers: vector Key functions or function families: __attribute__

## Control Flow
Control flow is intentionally shallow and localized so the backend transformation under test stays easy for the dg harness to observe.

## Dependencies
DejaGNU directives used: do, final, options

## Integration Points
The file integrates with the testsuite validation layer through assembler regex scans.

## Risks
Regex-based assembler or dump matching can fail after legitimate scheduling, register-allocation, or comment-format changes even when semantics stay correct. Optimization level is part of the contract here; changing it can alter idiom recognition, inlining, and block layout enough to invalidate the expected pattern.

## Test/Build Signals
`dg-do`: compile `dg-options`: "-O3" `dg-final` checks include scan-assembler-not "dup".
