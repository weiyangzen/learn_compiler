# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/eon_1.c

## Purpose
This file is a logical-instruction codegen test in GCC's AArch64 testsuite. It drives a `compile` test with compiler options "-O2". Its success criterion is tied to assembler shape rather than program output.

## Important APIs/Data Structures
Typedefs/vector aliases: int64_t, b Key functions or function families: test_eon, test_not, test_vec_eon, test_vec_not

## Control Flow
Control flow is intentionally shallow and localized so the backend transformation under test stays easy for the dg harness to observe. Observed structural cues in the source are for=1, return=4.

## Dependencies
DejaGNU directives used: do, final, options

## Integration Points
The file integrates with the testsuite validation layer through assembler regex scans.

## Risks
Regex-based assembler or dump matching can fail after legitimate scheduling, register-allocation, or comment-format changes even when semantics stay correct. Optimization level is part of the contract here; changing it can alter idiom recognition, inlining, and block layout enough to invalidate the expected pattern.

## Test/Build Signals
`dg-do`: compile `dg-options`: "-O2" `dg-final` checks include scan-assembler-not "\tf?mov\t", scan-assembler-times "\\teon\\tx\[0-9\]+, x\[0-9\]+, x\[0-9\]+" 1, scan-assembler-times "\\tmvn\\tx\[0-9\]+, x\[0-9\]+" 1, scan-assembler-times "\\teor\\tv\[0-9\]+\.8b, v\[0-9\]+\.8b, v\[0-9\]+\.8b" 1, and 1 more.
