# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/bitfield-bitint-abi-align16.c

## Purpose
This file is a AArch64 _BitInt ABI/layout regression test in GCC's AArch64 testsuite. It drives a `compile { target bitint` test with additional options "-std=c23 -O2 -fno-stack-protector -save-temps -fno-schedule-insns -fno-schedule-insns2 -fno-late-combine-instructions". Its success criterion is tied to assembler shape rather than program output.

## Important APIs/Data Structures
Preprocessor helpers: ALIGN Key functions or function families: f1, f8, f16, fp, f1p, f8p, f16p, g1, g8, g16, gp, g1p, and 25 more

## Control Flow
Control flow is intentionally shallow: 37 small function bodies are used as independent probes so GCC's optimizer cannot hide the code shape being checked. Observed structural cues in the source are for=1.

## Dependencies
Direct includes: bitfield-bitint-abi.h DejaGNU directives used: additional-options, do, final

## Integration Points
It directly composes with sibling helper files sources/gcc/gcc/testsuite/gcc.target/aarch64/bitfield-bitint-abi.h. The file integrates with the testsuite validation layer through structured function-body matching.

## Risks
Regex-based assembler or dump matching can fail after legitimate scheduling, register-allocation, or comment-format changes even when semantics stay correct. Optimization level is part of the contract here; changing it can alter idiom recognition, inlining, and block layout enough to invalidate the expected pattern.

## Test/Build Signals
`dg-do`: compile { target bitint `dg-additional-options`: "-std=c23 -O2 -fno-stack-protector -save-temps -fno-schedule-insns -fno-schedule-insns2 -fno-late-combine-instructions" `dg-final` checks include check-function-bodies "**" "" "".
