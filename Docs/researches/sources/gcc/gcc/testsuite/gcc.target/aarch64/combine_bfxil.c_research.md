# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/combine_bfxil.c

## Purpose
This file is a bitfield combine optimization test in GCC's AArch64 testsuite. It drives a `run` test with compiler options "-O2 --save-temps". Its success criterion is tied to assembler shape rather than program output. A small runtime path is present so the test can reject wrong-code with `abort()` instead of relying only on pattern matching.

## Important APIs/Data Structures
Key functions or function families: combine_zero_extended_int, combine_balanced, combine_minimal, combine_unbalanced, combine_balanced_int, combine_unbalanced_int, __attribute__, foo4, foo5, foo6, main

## Control Flow
Control flow is intentionally shallow: 11 small function bodies are used as independent probes so GCC's optimizer cannot hide the code shape being checked. Observed structural cues in the source are if=12, return=7. Where runtime checking is used, the success path falls through and any mismatch terminates with `abort()`.

## Dependencies
DejaGNU directives used: do, final, options

## Integration Points
The file integrates with the testsuite validation layer through assembler regex scans.

## Risks
Regex-based assembler or dump matching can fail after legitimate scheduling, register-allocation, or comment-format changes even when semantics stay correct. Optimization level is part of the contract here; changing it can alter idiom recognition, inlining, and block layout enough to invalidate the expected pattern.

## Test/Build Signals
`dg-do`: run `dg-options`: "-O2 --save-temps" `dg-final` checks include scan-assembler-not "uxtw\\t", scan-assembler-times "bfxil\\t" 3, scan-assembler-times "bfi\\t" 15.
