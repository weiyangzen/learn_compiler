# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/dbl_mov_immediate_1.c

## Purpose
This file is a constant materialization test in GCC's AArch64 testsuite. It drives a `compile` test with compiler options "-O3 -mno-pc-relative-literal-loads". Its success criterion is tied to assembler shape rather than program output.

## Important APIs/Data Structures
Key functions or function families: d0, dn1, d1, d2, d3, d4

## Control Flow
Control flow is intentionally shallow and localized so the backend transformation under test stays easy for the dg harness to observe. Observed structural cues in the source are if=1, return=6.

## Dependencies
DejaGNU directives used: do, final, options, skip-if

## Integration Points
The file integrates with the testsuite validation layer through assembler regex scans.

## Risks
Regex-based assembler or dump matching can fail after legitimate scheduling, register-allocation, or comment-format changes even when semantics stay correct. Optimization level is part of the contract here; changing it can alter idiom recognition, inlining, and block layout enough to invalidate the expected pattern.

## Test/Build Signals
`dg-do`: compile `dg-options`: "-O3 -mno-pc-relative-literal-loads" `dg-final` checks include scan-assembler-times "movi\td\[0-9\]+, #?0" 1, scan-assembler-times "adrp\tx\[0-9\]+, " 2, scan-assembler-times "ldr\td\[0-9\]+, \\\[x\[0-9\], #:lo12:" 2, scan-assembler-times "fmov\td\[0-9\]+, 1\\\.5e\\\+0" 1, and 6 more. `dg-skip-if` expectations are present.
