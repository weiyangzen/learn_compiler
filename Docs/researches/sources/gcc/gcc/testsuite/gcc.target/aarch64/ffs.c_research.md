# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/ffs.c

## Purpose
This file is a bit-operation instruction selection test in GCC's AArch64 testsuite. It drives a `compile` test with additional options "--save-temps -O2". Its success criterion is tied to assembler shape rather than program output.

## Important APIs/Data Structures
Compiler builtins: __builtin_ffs, __builtin_ffsll Pragmas: GCC target "+nocssc", GCC target "+cssc" Key functions or function families: ffsw1, ffsx1, ffsw2, ffsx2

## Control Flow
Control flow is intentionally shallow: 4 small function bodies are used as independent probes so GCC's optimizer cannot hide the code shape being checked. Observed structural cues in the source are return=4.

## Dependencies
Direct includes: stdint.h DejaGNU directives used: additional-options, do, final

## Integration Points
The file integrates with the testsuite validation layer through structured function-body matching.

## Risks
Regex-based assembler or dump matching can fail after legitimate scheduling, register-allocation, or comment-format changes even when semantics stay correct. Optimization level is part of the contract here; changing it can alter idiom recognition, inlining, and block layout enough to invalidate the expected pattern.

## Test/Build Signals
`dg-do`: compile `dg-additional-options`: "--save-temps -O2" `dg-final` checks include check-function-bodies "**" "" "".
