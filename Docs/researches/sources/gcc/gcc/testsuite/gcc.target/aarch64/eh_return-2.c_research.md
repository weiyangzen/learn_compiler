# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/eh_return-2.c

## Purpose
This file is a exception-return lowering test in GCC's AArch64 testsuite. It drives a `compile` test. Its success criterion is tied to assembler shape rather than program output.

## Important APIs/Data Structures
Compiler builtins: __builtin_eh_return Key functions or function families: foo

## Control Flow
Control flow is intentionally shallow: 1 small function bodies are used as independent probes so GCC's optimizer cannot hide the code shape being checked.

## Dependencies
DejaGNU directives used: do, final

## Integration Points
The file integrates with the testsuite validation layer through assembler regex scans.

## Risks
Regex-based assembler or dump matching can fail after legitimate scheduling, register-allocation, or comment-format changes even when semantics stay correct.

## Test/Build Signals
`dg-do`: compile `dg-final` checks include scan-assembler "add\tsp, sp, x5", scan-assembler "br\tx6".
