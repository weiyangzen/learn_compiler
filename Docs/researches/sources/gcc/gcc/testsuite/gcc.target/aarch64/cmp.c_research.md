# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/cmp.c

## Purpose
This file is a compare/branch instruction selection test in GCC's AArch64 testsuite. It drives a `compile` test with compiler options "-O2". Its success criterion is tied to assembler shape rather than program output.

## Important APIs/Data Structures
Typedefs/vector aliases: s64 Key functions or function families: cmp_si_test1, cmp_si_test2, cmp_di_test1, cmp_di_test2, cmp_di_test3, cmp_di_test4

## Control Flow
Control flow is intentionally shallow and localized so the backend transformation under test stays easy for the dg harness to observe. Observed structural cues in the source are if=6, return=12.

## Dependencies
DejaGNU directives used: do, final, options

## Integration Points
The file integrates with the testsuite validation layer through assembler regex scans.

## Risks
Regex-based assembler or dump matching can fail after legitimate scheduling, register-allocation, or comment-format changes even when semantics stay correct. Optimization level is part of the contract here; changing it can alter idiom recognition, inlining, and block layout enough to invalidate the expected pattern.

## Test/Build Signals
`dg-do`: compile `dg-options`: "-O2" `dg-final` checks include scan-assembler-times "cmp\tw\[0-9\]+, w\[0-9\]+" 2, scan-assembler-times "cmp\tx\[0-9\]+, x\[0-9\]+" 2, scan-assembler-times "cmp\tx\[0-9\]+, w\[0-9\]+, sxtw" 2.
