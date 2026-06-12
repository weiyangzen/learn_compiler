# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/crc-builtin-pmul64.c

## Purpose
This file is a CRC recognition/code-generation test in GCC's AArch64 testsuite. It drives a `compile` test with compiler options "-march=armv8-a+crypto". Its success criterion is tied to assembler shape rather than program output.

## Important APIs/Data Structures
Compiler builtins: __builtin_crc16_data16, __builtin_crc16_data8, __builtin_crc32_data16, __builtin_crc32_data32, __builtin_crc32_data8, __builtin_crc8_data8, __builtin_rev_crc16_data16, __builtin_rev_crc16_data8, __builtin_rev_crc32_data16, __builtin_rev_crc32_data32, and 2 more Key functions or function families: crc8_data8, crc16_data8, crc16_data16, crc32_data8, crc32_data16, crc32_data32, rev_crc8_data8, rev_crc16_data8, rev_crc16_data16, rev_crc32_data8, rev_crc32_data16, rev_crc32_data32

## Control Flow
Control flow is intentionally shallow and localized so the backend transformation under test stays easy for the dg harness to observe. Observed structural cues in the source are return=12.

## Dependencies
Direct includes: stdint.h DejaGNU directives used: final, options

## Integration Points
The file integrates with the testsuite validation layer through assembler regex scans.

## Risks
Regex-based assembler or dump matching can fail after legitimate scheduling, register-allocation, or comment-format changes even when semantics stay correct.

## Test/Build Signals
`dg-options`: "-march=armv8-a+crypto" `dg-final` checks include scan-assembler-times "pmull" 24.
