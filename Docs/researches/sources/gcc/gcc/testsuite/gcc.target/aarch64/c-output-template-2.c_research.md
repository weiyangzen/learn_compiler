# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/c-output-template-2.c

## Purpose
This file is a inline-asm operand template formatting test in GCC's AArch64 testsuite. It drives a `compile` test. Its success criterion is tied to assembler shape rather than program output.

## Important APIs/Data Structures
Key functions or function families: test

## Control Flow
Control flow is intentionally shallow and localized so the backend transformation under test stays easy for the dg harness to observe.

## Dependencies
DejaGNU directives used: do, final

## Integration Points
The file integrates with the testsuite validation layer through assembler regex scans.

## Risks
Regex-based assembler or dump matching can fail after legitimate scheduling, register-allocation, or comment-format changes even when semantics stay correct.

## Test/Build Signals
`dg-do`: compile `dg-final` checks include scan-assembler "@ test".
