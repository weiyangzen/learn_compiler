# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/bsl-idiom.c

## Purpose
This file is a BSL idiom recognition test in GCC's AArch64 testsuite. It drives a `run` test with compiler options "-O2 -fdump-rtl-combine --save-temps". Its success criterion is tied to assembler shape, RTL-dump patterns rather than program output. A small runtime path is present so the test can reject wrong-code with `abort()` instead of relying only on pattern matching.

## Important APIs/Data Structures
Preprocessor helpers: force_simd Key functions or function families: __attribute__, main

## Control Flow
Control flow is intentionally shallow and localized so the backend transformation under test stays easy for the dg harness to observe. Observed structural cues in the source are if=2, for=1, return=5. Where runtime checking is used, the success path falls through and any mismatch terminates with `abort()`.

## Dependencies
DejaGNU directives used: do, final, options

## Integration Points
The file integrates with the testsuite validation layer through assembler regex scans, RTL combine dumps.

## Risks
Regex-based assembler or dump matching can fail after legitimate scheduling, register-allocation, or comment-format changes even when semantics stay correct. Optimization level is part of the contract here; changing it can alter idiom recognition, inlining, and block layout enough to invalidate the expected pattern.

## Test/Build Signals
`dg-do`: run `dg-options`: "-O2 -fdump-rtl-combine --save-temps" `dg-final` checks include scan-assembler-times "bsl\tv\[0-9\]" 2, scan-assembler-times "fmov\td\[0-9\]" 6, scan-assembler-times "fmov\tx\[0-9\]" 2, scan-assembler-not "bif\tv\[0-9\]", and 3 more.
