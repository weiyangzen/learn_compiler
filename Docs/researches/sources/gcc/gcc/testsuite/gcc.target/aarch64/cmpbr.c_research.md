# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/cmpbr.c

## Purpose
This file is a compare/branch instruction selection test in GCC's AArch64 testsuite. It drives a `compile` test with compiler options "-march=armv9.5-a+cmpbr -O2". Its success criterion is tied to assembler shape rather than program output.

## Important APIs/Data Structures
Typedefs/vector aliases: u8, i8, u16, i16, u32, i32, u64, i64 Preprocessor helpers: COMPARE, COMPARE_ALL, STORE_1, STORE_2, STORE_4, STORE_8, STORE_16, STORE_32, STORE_64, STORE_128, and 2 more Compiler builtins: __builtin_expect Key functions or function families: u8_x0_eq_x1, u8_x0_ne_x1, u8_x0_ult_x1, u8_x0_ule_x1, u8_x0_ugt_x1, u8_x0_uge_x1, i8_x0_slt_x1, i8_x0_sle_x1, i8_x0_sgt_x1, i8_x0_sge_x1, u16_x0_eq_x1, u16_x0_ne_x1, and 186 more

## Control Flow
Control flow is intentionally shallow: 198 small function bodies are used as independent probes so GCC's optimizer cannot hide the code shape being checked. Observed structural cues in the source are if=1, for=3, return=2. `__builtin_expect` is used to bias CFG edges so branch-oriented patterns such as `cmpbr` or compare-and-branch instructions become preferable.

## Dependencies
Direct includes: stdint.h DejaGNU directives used: do, final, options

## Integration Points
The file integrates with the testsuite validation layer through structured function-body matching.

## Risks
Regex-based assembler or dump matching can fail after legitimate scheduling, register-allocation, or comment-format changes even when semantics stay correct. Optimization level is part of the contract here; changing it can alter idiom recognition, inlining, and block layout enough to invalidate the expected pattern.

## Test/Build Signals
`dg-do`: compile `dg-options`: "-march=armv9.5-a+cmpbr -O2" `dg-final` checks include check-function-bodies "**" "*/" "" { target *-*-*.
