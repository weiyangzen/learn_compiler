# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/bitfield-abi-warning-align8-O2.c

## Purpose
This file is a bitfield ABI warning regression test in GCC's AArch64 testsuite. It drives a `compile` test with compiler options "-O2 -fno-stack-protector -save-temps". Its success criterion is tied to assembler shape rather than program output.

## Important APIs/Data Structures
Preprocessor helpers: ALIGN, EXTRA

## Control Flow
Control flow is intentionally shallow and localized so the backend transformation under test stays easy for the dg harness to observe.

## Dependencies
Direct includes: bitfield-abi-warning.h DejaGNU directives used: do, final, options

## Integration Points
It directly composes with sibling helper files sources/gcc/gcc/testsuite/gcc.target/aarch64/bitfield-abi-warning.h. The file integrates with the testsuite validation layer through assembler regex scans.

## Risks
Regex-based assembler or dump matching can fail after legitimate scheduling, register-allocation, or comment-format changes even when semantics stay correct. Optimization level is part of the contract here; changing it can alter idiom recognition, inlining, and block layout enough to invalidate the expected pattern.

## Test/Build Signals
`dg-do`: compile `dg-options`: "-O2 -fno-stack-protector -save-temps" `dg-final` checks include scan-assembler-times "and\tw0, w1, 1" 18, scan-assembler-times "and\tw0, w2, 1" 4, scan-assembler-times "and\tw0, w0, 1" 11.
