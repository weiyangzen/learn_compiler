# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/fcvt_nosimd.c

## Purpose
This file is a floating-point instruction selection test in GCC's AArch64 testsuite. It drives a `compile` test with compiler options "-march=armv8-a+nosimd". Its success criterion is tied to assembler shape rather than program output.

## Important APIs/Data Structures
Key functions or function families: test_double_to_uint64, test_double_to_int64, test_float_to_uint32, test_float_to_int32

## Control Flow
Control flow is intentionally shallow and localized so the backend transformation under test stays easy for the dg harness to observe. Observed structural cues in the source are return=4.

## Dependencies
Direct includes: stdint.h DejaGNU directives used: do, final, options

## Integration Points
The file integrates with the testsuite validation layer through assembler regex scans.

## Risks
Regex-based assembler or dump matching can fail after legitimate scheduling, register-allocation, or comment-format changes even when semantics stay correct.

## Test/Build Signals
`dg-do`: compile `dg-options`: "-march=armv8-a+nosimd" `dg-final` checks include scan-assembler-not {\tfcvtz[su]\td[0-9]*, d[0-9]*, scan-assembler-not {\tfcvtz[su]\ts[0-9]*, s[0-9]*.
