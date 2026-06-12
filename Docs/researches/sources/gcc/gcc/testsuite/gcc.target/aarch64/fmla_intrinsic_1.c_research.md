# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/fmla_intrinsic_1.c

## Purpose
This file is a floating-point instruction selection test in GCC's AArch64 testsuite. It drives a `run` test with compiler options "-O3 --save-temps". Its success criterion is tied to assembler shape rather than program output.

## Important APIs/Data Structures
Preprocessor helpers: DELTA, TEST_VMLA, BUILD_VARS, POOL2, POOL4, EMPTY2, EMPTY4, BUILD_TEST Key functions or function families: BUILD_TEST

## Control Flow
Control flow is intentionally shallow and localized so the backend transformation under test stays easy for the dg harness to observe. Observed structural cues in the source are if=5, for=4, return=1. Where runtime checking is used, the success path falls through and any mismatch terminates with `abort()`.

## Dependencies
Direct includes: arm_neon.h DejaGNU directives used: do, final, options

## Integration Points
The file integrates with the testsuite validation layer through assembler regex scans. It also exercises the target intrinsic headers, so frontend type checking and backend lowering are both in play.

## Risks
Regex-based assembler or dump matching can fail after legitimate scheduling, register-allocation, or comment-format changes even when semantics stay correct. Optimization level is part of the contract here; changing it can alter idiom recognition, inlining, and block layout enough to invalidate the expected pattern.

## Test/Build Signals
`dg-do`: run `dg-options`: "-O3 --save-temps" `dg-final` checks include scan-assembler-times "fmla\\tv\[0-9\]+\.2s, v\[0-9\]+\.2s, v\[0-9\]+\.s\\\[\[0-9\]+\\\]" 2, scan-assembler-times "fmla\\tv\[0-9\]+\.4s, v\[0-9\]+\.4s, v\[0-9\]+\.s\\\[\[0-9\]+\\\]" 2, scan-assembler-times "fmadd\\td\[0-9\]+\, d\[0-9\]+\, d\[0-9\]+\, d\[0-9\]+" 1 { target aarch64_big_endian, scan-assembler-times "fmadd\\td\[0-9\]+\, d\[0-9\]+\, d\[0-9\]+\, d\[0-9\]+" 2 { target aarch64_little_endian, and 2 more.
