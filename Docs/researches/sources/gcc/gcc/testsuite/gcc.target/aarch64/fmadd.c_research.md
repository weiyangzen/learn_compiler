# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/fmadd.c

## Purpose
This file is a floating-point instruction selection test in GCC's AArch64 testsuite. It drives a `compile` test with compiler options "-O2". Its success criterion is tied to assembler shape rather than program output.

## Important APIs/Data Structures
Key functions or function families: test_fma1, test_fma2, test_fnma1, test_fnma2, test_fms1, test_fms2, test_fnms1, test_fnms2

## Control Flow
Control flow is intentionally shallow and localized so the backend transformation under test stays easy for the dg harness to observe. Observed structural cues in the source are return=8.

## Dependencies
DejaGNU directives used: do, final, options

## Integration Points
The file integrates with the testsuite validation layer through assembler regex scans.

## Risks
Regex-based assembler or dump matching can fail after legitimate scheduling, register-allocation, or comment-format changes even when semantics stay correct. Optimization level is part of the contract here; changing it can alter idiom recognition, inlining, and block layout enough to invalidate the expected pattern.

## Test/Build Signals
`dg-do`: compile `dg-options`: "-O2" `dg-final` checks include scan-assembler-times "fmadd\td\[0-9\]" 1, scan-assembler-times "fmadd\ts\[0-9\]" 1, scan-assembler-times "fmsub\td\[0-9\]" 1, scan-assembler-times "fmsub\ts\[0-9\]" 1, and 4 more.
