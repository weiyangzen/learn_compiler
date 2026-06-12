# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/cpymem-size.c

## Purpose
This file is a memcpy expansion threshold test in GCC's AArch64 testsuite. It drives a `compile` test with compiler options "-Os". Its success criterion is tied to assembler shape rather than program output.

## Important APIs/Data Structures
Compiler builtins: __builtin_memcpy Key functions or function families: cpy_127, cpy_128

## Control Flow
Control flow is intentionally shallow and localized so the backend transformation under test stays easy for the dg harness to observe.

## Dependencies
Direct includes: stdlib.h DejaGNU directives used: do, final, options

## Integration Points
The file integrates with the testsuite validation layer through structured function-body matching.

## Risks
Regex-based assembler or dump matching can fail after legitimate scheduling, register-allocation, or comment-format changes even when semantics stay correct. Optimization level is part of the contract here; changing it can alter idiom recognition, inlining, and block layout enough to invalidate the expected pattern.

## Test/Build Signals
`dg-do`: compile `dg-options`: "-Os" `dg-final` checks include check-function-bodies "**" "" "".
