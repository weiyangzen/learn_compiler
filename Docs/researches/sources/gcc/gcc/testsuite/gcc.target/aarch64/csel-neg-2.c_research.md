# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/csel-neg-2.c

## Purpose
This file is a conditional-select instruction selection test in GCC's AArch64 testsuite. It drives a `compile` test with compiler options "-O2 -ffast-math -fno-ssa-phiopt". Its success criterion is tied to assembler shape rather than program output.

## Important APIs/Data Structures
Key functions or function families: a2

## Control Flow
Control flow is intentionally shallow and localized so the backend transformation under test stays easy for the dg harness to observe. Observed structural cues in the source are if=1, return=2.

## Dependencies
DejaGNU directives used: do, final, options

## Integration Points
The file integrates with the testsuite validation layer through assembler regex scans.

## Risks
Regex-based assembler or dump matching can fail after legitimate scheduling, register-allocation, or comment-format changes even when semantics stay correct. Optimization level is part of the contract here; changing it can alter idiom recognition, inlining, and block layout enough to invalidate the expected pattern.

## Test/Build Signals
`dg-do`: compile `dg-options`: "-O2 -ffast-math -fno-ssa-phiopt" `dg-final` checks include scan-assembler-not "\tfcmp\t", scan-assembler-not "\tfcsel\t", scan-assembler "\tfneg\t".
