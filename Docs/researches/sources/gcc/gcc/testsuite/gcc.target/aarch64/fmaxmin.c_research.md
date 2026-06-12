# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/fmaxmin.c

## Purpose
This file is a floating-point instruction selection test in GCC's AArch64 testsuite. It drives a `run` test with compiler options "-O2 -ftree-vectorize -fno-inline -fno-vect-cost-model -save-temps". Its success criterion is tied to assembler shape rather than program output.

## Important APIs/Data Structures
Preprocessor helpers: isnan, isinf, NAN, INFINITY, NUM_ELEMS, DEF_MAXMIN Compiler builtins: __builtin_inf, __builtin_isinf, __builtin_isnan, __builtin_nan Pragmas: GCC target "+nosve" Key functions or function families: DEF_MAXMIN

## Control Flow
Control flow is intentionally shallow and localized so the backend transformation under test stays easy for the dg harness to observe. Observed structural cues in the source are if=4, for=1, return=1. Where runtime checking is used, the success path falls through and any mismatch terminates with `abort()`.

## Dependencies
DejaGNU directives used: do, final, options

## Integration Points
The file integrates with the testsuite validation layer through assembler regex scans.

## Risks
Regex-based assembler or dump matching can fail after legitimate scheduling, register-allocation, or comment-format changes even when semantics stay correct. Optimization level is part of the contract here; changing it can alter idiom recognition, inlining, and block layout enough to invalidate the expected pattern.

## Test/Build Signals
`dg-do`: run `dg-options`: "-O2 -ftree-vectorize -fno-inline -fno-vect-cost-model -save-temps" `dg-final` checks include scan-assembler-times "fmaxnm\tv\[0-9\]+\.4s, v\[0-9\]+\.4s, v\[0-9\]+\.4s" 1, scan-assembler-times "fmaxnm\tv\[0-9\]+\.2d, v\[0-9\]+\.2d, v\[0-9\]+\.2d" 1, scan-assembler-times "fminnm\tv\[0-9\]+\.4s, v\[0-9\]+\.4s, v\[0-9\]+\.4s" 1, scan-assembler-times "fminnm\tv\[0-9\]+\.2d, v\[0-9\]+\.2d, v\[0-9\]+\.2d" 1.
