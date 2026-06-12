# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/extract_zero_extend.c

## Purpose
This file is a extend/extract combine test in GCC's AArch64 testsuite. It drives a `compile` test with compiler options "-O3 -fdump-rtl-final". Its success criterion is tied to assembler shape rather than program output.

## Important APIs/Data Structures
Key functions or function families: foo_div16qi, foo_div8qi, foo_div8hi, foo_div4hi, foo_siv16qi, foo_siv8qi, foo_siv8hi, foo_siv4hi

## Control Flow
Control flow is intentionally shallow: 8 small function bodies are used as independent probes so GCC's optimizer cannot hide the code shape being checked. Observed structural cues in the source are return=8.

## Dependencies
DejaGNU directives used: do, final, options

## Integration Points
The file integrates with the testsuite validation layer through assembler regex scans.

## Risks
Regex-based assembler or dump matching can fail after legitimate scheduling, register-allocation, or comment-format changes even when semantics stay correct. Optimization level is part of the contract here; changing it can alter idiom recognition, inlining, and block layout enough to invalidate the expected pattern.

## Test/Build Signals
`dg-do`: compile `dg-options`: "-O3 -fdump-rtl-final" `dg-final` checks include scan-assembler-times "umov\\t" 8, scan-assembler-not "and\\t".
