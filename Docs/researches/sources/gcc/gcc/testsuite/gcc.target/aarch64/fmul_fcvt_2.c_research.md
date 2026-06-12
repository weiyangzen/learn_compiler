# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/fmul_fcvt_2.c

## Purpose
This file is a floating-point instruction selection test in GCC's AArch64 testsuite. It drives a `run` test with compiler options "-save-temps -O2 -ftree-vectorize -fno-inline -fno-vect-cost-model". Its success criterion is tied to assembler shape rather than program output. A small runtime path is present so the test can reject wrong-code with `abort()` instead of relying only on pattern matching.

## Important APIs/Data Structures
Preprocessor helpers: N, FUNC_DEF, FUNC_CHECK Compiler builtins: __builtin_abort Pragmas: GCC target "+nosve" Key functions or function families: reset_ints, check_result, main

## Control Flow
Control flow is intentionally shallow and localized so the backend transformation under test stays easy for the dg harness to observe. Observed structural cues in the source are if=1, for=4, while=1, return=1. Where runtime checking is used, the success path falls through and any mismatch terminates with `abort()`.

## Dependencies
DejaGNU directives used: do, final, options

## Integration Points
The file integrates with the testsuite validation layer through assembler regex scans.

## Risks
Regex-based assembler or dump matching can fail after legitimate scheduling, register-allocation, or comment-format changes even when semantics stay correct. Optimization level is part of the contract here; changing it can alter idiom recognition, inlining, and block layout enough to invalidate the expected pattern.

## Test/Build Signals
`dg-do`: run `dg-options`: "-save-temps -O2 -ftree-vectorize -fno-inline -fno-vect-cost-model" `dg-final` checks include scan-assembler-not "fmul\tv\[0-9\]*.*", scan-assembler-times "fcvtzs\tv\[0-9\]+.4s, v\[0-9\]+.4s*.*#2" 1, scan-assembler-times "fcvtzs\tv\[0-9\]+.4s, v\[0-9\]+.4s*.*#3" 1, scan-assembler-times "fcvtzs\tv\[0-9\]+.4s, v\[0-9\]+.4s*.*#4" 1.
