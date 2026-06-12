# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/eor3-opt.c

## Purpose
This file is a logical-instruction codegen test in GCC's AArch64 testsuite. It drives a `compile` test with additional options "-O2 -fno-schedule-insns -fno-schedule-insns2". Its success criterion is tied to assembler shape rather than program output.

## Important APIs/Data Structures
Preprocessor helpers: EOR_SCALAR_FN, EOR_VEC_FN Pragmas: GCC target ("+sha3") Key functions or function families: EOR_VEC_FN, not_eor3_int64_t

## Control Flow
Control flow is intentionally shallow and localized so the backend transformation under test stays easy for the dg harness to observe. Observed structural cues in the source are return=3.

## Dependencies
Direct includes: arm_neon.h DejaGNU directives used: additional-options, do, final

## Integration Points
The file integrates with the testsuite validation layer through structured function-body matching. It also exercises the target intrinsic headers, so frontend type checking and backend lowering are both in play.

## Risks
Regex-based assembler or dump matching can fail after legitimate scheduling, register-allocation, or comment-format changes even when semantics stay correct. Optimization level is part of the contract here; changing it can alter idiom recognition, inlining, and block layout enough to invalidate the expected pattern.

## Test/Build Signals
`dg-do`: compile `dg-additional-options`: "-O2 -fno-schedule-insns -fno-schedule-insns2" `dg-final` checks include check-function-bodies "**" "" {.
