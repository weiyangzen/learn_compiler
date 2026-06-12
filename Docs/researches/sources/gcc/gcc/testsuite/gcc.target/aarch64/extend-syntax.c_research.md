# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/extend-syntax.c

## Purpose
This file is a extend/extract combine test in GCC's AArch64 testsuite. It drives a `compile` test with compiler options "-O2". Its success criterion is tied to assembler shape rather than program output.

## Important APIs/Data Structures
Key functions or function families: add2, sub1, adds1, adds2, subs1, subs2, cmp, cmp2

## Control Flow
Control flow is intentionally shallow and localized so the backend transformation under test stays easy for the dg harness to observe. Observed structural cues in the source are return=12.

## Dependencies
DejaGNU directives used: do, final, options

## Integration Points
The file integrates with the testsuite validation layer through assembler regex scans, structured function-body matching.

## Risks
Regex-based assembler or dump matching can fail after legitimate scheduling, register-allocation, or comment-format changes even when semantics stay correct. Optimization level is part of the contract here; changing it can alter idiom recognition, inlining, and block layout enough to invalidate the expected pattern.

## Test/Build Signals
`dg-do`: compile `dg-options`: "-O2" `dg-final` checks include scan-assembler-times "add\tx0, x0, w1, uxtw" 1 { target ilp32, scan-assembler-times "add\tw0, w0, w1, lsl 3" 2 { target ilp32, scan-assembler-times "sub\tx0, x0, w1, uxtw" 1 { target ilp32, scan-assembler-times "sub\tw0, w0, w1, lsl 3" 2 { target ilp32, and 8 more.
