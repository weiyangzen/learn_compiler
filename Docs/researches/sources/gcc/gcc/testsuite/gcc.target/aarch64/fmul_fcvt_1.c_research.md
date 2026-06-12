# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/fmul_fcvt_1.c

## Purpose
This file is a floating-point instruction selection test in GCC's AArch64 testsuite. It drives a `run` test with compiler options "-save-temps -O2 -fno-inline". Its success criterion is tied to assembler shape rather than program output. A small runtime path is present so the test can reject wrong-code with `abort()` instead of relying only on pattern matching.

## Important APIs/Data Structures
Preprocessor helpers: FUNC_DEFS, FUNC_DEFD, FUNC_TESTS, FUNC_TESTD Compiler builtins: __builtin_abort Key functions or function families: main

## Control Flow
Control flow is intentionally shallow and localized so the backend transformation under test stays easy for the dg harness to observe. Observed structural cues in the source are if=8, for=1, while=2, return=9. Where runtime checking is used, the success path falls through and any mismatch terminates with `abort()`.

## Dependencies
DejaGNU directives used: do, final, options

## Integration Points
The file integrates with the testsuite validation layer through assembler regex scans.

## Risks
Regex-based assembler or dump matching can fail after legitimate scheduling, register-allocation, or comment-format changes even when semantics stay correct. Optimization level is part of the contract here; changing it can alter idiom recognition, inlining, and block layout enough to invalidate the expected pattern.

## Test/Build Signals
`dg-do`: run `dg-options`: "-save-temps -O2 -fno-inline" `dg-final` checks include scan-assembler-times "fcvtzs\tw\[0-9\], s\[0-9\]*.*#2" 1, scan-assembler-times "fcvtzs\tx\[0-9\], s\[0-9\]*.*#2" 1, scan-assembler-times "fcvtzs\tx\[0-9\], d\[0-9\]*.*#2" 1, scan-assembler-times "fcvtzs\tw\[0-9\], d\[0-9\]*.*#2" 1, and 28 more.
