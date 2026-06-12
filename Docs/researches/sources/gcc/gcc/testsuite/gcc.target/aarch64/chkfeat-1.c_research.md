# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/chkfeat-1.c

## Purpose
This file is a AArch64 builtin lowering test in GCC's AArch64 testsuite. It drives a `compile` test with compiler options "-O2 -mbranch-protection=none". Its success criterion is tied to assembler shape rather than program output.

## Important APIs/Data Structures
Compiler builtins: __builtin_aarch64_chkfeat Key functions or function families: foo1, foo2, foo3, foo4, foo5

## Control Flow
Control flow is intentionally shallow: 5 small function bodies are used as independent probes so GCC's optimizer cannot hide the code shape being checked. Observed structural cues in the source are return=4.

## Dependencies
DejaGNU directives used: do, final, options

## Integration Points
The file integrates with the testsuite validation layer through structured function-body matching.

## Risks
Regex-based assembler or dump matching can fail after legitimate scheduling, register-allocation, or comment-format changes even when semantics stay correct. Optimization level is part of the contract here; changing it can alter idiom recognition, inlining, and block layout enough to invalidate the expected pattern.

## Test/Build Signals
`dg-do`: compile `dg-options`: "-O2 -mbranch-protection=none" `dg-final` checks include check-function-bodies "**" "" "".
